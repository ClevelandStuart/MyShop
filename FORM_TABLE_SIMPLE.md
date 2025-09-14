# FormTable 简化版组件

一个简洁的 Vue 3 + TypeScript + Element Plus 表格组件，专注于在 ElForm 中嵌套 ElTable，支持行内编辑和验证。

## 设计理念

- **最小化**：保持组件简洁，只包含核心功能
- **灵活性**：继承 ElTable 和 ElForm 的所有功能
- **专注性**：专注于行内编辑和数据验证

## 核心功能

- ✅ **行内编辑**：点击编辑按钮进入编辑状态
- ✅ **表单验证**：支持 Element Plus 的所有验证规则
- ✅ **数据绑定**：支持 v-model 双向绑定
- ✅ **插槽定制**：灵活的插槽系统
- ✅ **ElTable 继承**：完全继承 ElTable 的所有属性和事件

## 基础用法

```vue
<template>
  <div>
    <!-- 工具栏 -->
    <div class="toolbar">
      <el-button type="primary" @click="handleAdd">新增</el-button>
    </div>
    
    <!-- FormTable -->
    <FormTable
      :columns="columns"
      v-model:data="tableData"
      v-model:edit-index="editIndex"
      :rules="rules"
      stripe
      border
      height="400"
      @edit="handleEdit"
      @save="handleSave"
      @cancel="handleCancel"
      @delete="handleDelete"
      @row-click="handleRowClick"
      @selection-change="handleSelectionChange"
    >
      <!-- 自定义编辑组件 -->
      <template #name-edit="{ row }">
        <el-input v-model="row.name" placeholder="请输入姓名" />
      </template>
      
      <template #age-edit="{ row }">
        <el-input-number v-model="row.age" :min="0" :max="120" />
      </template>
      
      <!-- 操作列 -->
      <template #operation="{ scope, editIndex }">
        <template v-if="editIndex === scope.$index">
          <el-button type="primary" size="small" @click="handleSave(scope.row, scope.$index)">
            保存
          </el-button>
          <el-button size="small" @click="handleCancel(scope.row, scope.$index)">
            取消
          </el-button>
        </template>
        <template v-else>
          <el-button type="primary" size="small" @click="handleEdit(scope.row, scope.$index)">
            编辑
          </el-button>
          <el-button type="danger" size="small" @click="handleDelete(scope.row, scope.$index)">
            删除
          </el-button>
        </template>
      </template>
    </FormTable>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import FormTable from './components/FormTable.vue'

const tableData = ref([
  { id: 1, name: '张三', age: 25 },
  { id: 2, name: '李四', age: 30 }
])

const editIndex = ref<number | null>(null)

const columns = [
  { prop: 'name', label: '姓名', width: 120 },
  { prop: 'age', label: '年龄', width: 100 }
]

const rules = {
  name: [{ required: true, message: '请输入姓名', trigger: 'blur' }],
  age: [{ required: true, message: '请输入年龄', trigger: 'blur' }]
}

const handleAdd = () => {
  tableData.value.push({ id: Date.now(), name: '', age: 0 })
  editIndex.value = tableData.value.length - 1
}

const handleEdit = (row: any, index: number) => {
  editIndex.value = index
}

const handleSave = (row: any, index: number) => {
  editIndex.value = null
  console.log('保存成功')
}

const handleCancel = (row: any, index: number) => {
  editIndex.value = null
}

const handleDelete = (row: any, index: number) => {
  tableData.value.splice(index, 1)
}
</script>
```

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| columns | 列配置 | `Column[]` | - |
| data | 表格数据 | `RowData[]` | - |
| editIndex | 当前编辑行索引 | `number \| null` | `null` |
| rules | 表单验证规则 | `Record<string, any>` | - |
| operationWidth | 操作列宽度 | `number \| string` | `180` |
| operationLabel | 操作列标题 | `string` | `'操作'` |
| operationFixed | 操作列固定 | `boolean \| 'left' \| 'right'` | `false` |

**注意**：组件通过 `v-bind="$attrs"` 自动继承 ElTable 的所有属性，如 `stripe`、`border`、`height`、`tree-props` 等。

### Column 配置

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| prop | 字段名 | `string` | - |
| label | 列标题 | `string` | - |
| width | 列宽度 | `number \| string` | - |
| minWidth | 最小列宽度 | `number \| string` | - |
| fixed | 固定列 | `boolean \| 'left' \| 'right'` | - |
| sortable | 排序 | `boolean` | - |
| align | 对齐方式 | `'left' \| 'center' \| 'right'` | - |
| headerAlign | 表头对齐方式 | `'left' \| 'center' \| 'right'` | - |
| showOverflowTooltip | 超出隐藏时显示 tooltip | `boolean` | - |
| formatter | 格式化函数 | `Function` | - |
| type | 列类型 | `'selection' \| 'index' \| 'expand'` | - |

### Events

| 事件名 | 说明 | 参数 |
|--------|------|------|
| update:data | 数据更新 | `(data: RowData[])` |
| update:editIndex | 编辑索引更新 | `(index: number \| null)` |
| edit | 编辑 | `(row: RowData, index: number)` |
| save | 保存 | `(row: RowData, index: number)` |
| cancel | 取消 | `(row: RowData, index: number)` |
| delete | 删除 | `(row: RowData, index: number)` |

**注意**：组件通过 `v-bind="$attrs"` 自动继承 ElTable 的所有事件，如 `@row-click`、`@selection-change`、`@sort-change` 等。

### Slots

| 插槽名 | 说明 | 参数 |
|--------|------|------|
| {prop}-edit | 列编辑插槽 | `{ row, column, index, editIndex }` |
| {prop}-cell | 列显示插槽 | `{ row, column, index, editIndex }` |
| operation | 操作列插槽 | `{ scope, editIndex }` |

### Methods

| 方法名 | 说明 | 参数 |
|--------|------|------|
| validate | 验证表单 | - |
| resetFields | 重置表单 | - |
| clearValidate | 清除验证 | - |

## 高级用法

### 树形表格

```vue
<FormTable
  :columns="columns"
  v-model:data="treeData"
  :tree-props="{ children: 'children', hasChildren: 'hasChildren' }"
  :default-expand-all="true"
  stripe
  border
  height="300"
/>
```

### 自定义验证

```javascript
const rules = {
  name: [
    { required: true, message: '请输入姓名', trigger: 'blur' },
    { min: 2, max: 10, message: '长度在 2 到 10 个字符', trigger: 'blur' }
  ],
  email: [
    { required: true, message: '请输入邮箱', trigger: 'blur' },
    { type: 'email', message: '请输入正确的邮箱格式', trigger: 'blur' }
  ]
}
```

### 自定义格式化

```javascript
const columns = [
  {
    prop: 'status',
    label: '状态',
    formatter: (row, column, cellValue) => {
      return cellValue === 'active' ? '启用' : '禁用'
    }
  }
]
```

## 样式定制

```css
.form-table-form-item :deep(.el-form-item__error) {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  z-index: 10;
  background: #fff;
  border: 1px solid #f56c6c;
  border-radius: 4px;
  padding: 4px 8px;
  font-size: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}
```

## 注意事项

1. **数据绑定**：使用 `v-model:data` 进行双向数据绑定
2. **编辑状态**：使用 `v-model:editIndex` 控制编辑状态
3. **插槽命名**：编辑插槽命名格式：`{prop}-edit`，显示插槽命名格式：`{prop}-cell`
4. **操作列**：操作列插槽名固定为 `operation`，只提供插槽，不包含默认UI和逻辑
5. **表单验证**：验证规则支持 Element Plus 的所有验证规则
6. **ElTable 继承**：组件通过 `v-bind="$attrs"` 自动继承 ElTable 的所有属性和事件
7. **属性传递**：所有 ElTable 的属性都可以直接使用，如 `stripe`、`border`、`height`、`tree-props` 等
8. **事件传递**：所有 ElTable 的事件都可以直接使用，如 `@row-click`、`@selection-change`、`@sort-change` 等

## 与复杂版本的区别

| 功能 | 简化版 | 复杂版 |
|------|--------|--------|
| 核心功能 | ✅ 行内编辑、验证 | ✅ 行内编辑、验证 |
| 分页 | ❌ | ✅ |
| 搜索 | ❌ | ✅ |
| 工具栏 | ❌ | ✅ |
| 树形表格 | ✅ | ✅ |
| 选择功能 | ✅ | ✅ |
| 排序筛选 | ✅ | ✅ |
| 响应式设计 | ❌ | ✅ |
| 深色模式 | ❌ | ✅ |
| 代码量 | 少 | 多 |
| 灵活性 | 高 | 高 |
| 学习成本 | 低 | 中 |

## 总结

简化版 FormTable 组件专注于核心功能，保持最小化的同时提供最大的灵活性。它完美继承了 ElTable 和 ElForm 的所有功能，适合需要简单行内编辑和验证的场景。

- 🎯 **专注核心**：只包含必要的行内编辑功能
- 🔧 **高度灵活**：完全继承 ElTable 和 ElForm 的功能
- 📦 **轻量级**：代码量少，学习成本低
- 🚀 **易于使用**：API 简单，上手快
