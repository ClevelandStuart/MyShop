# FormTable 组件

一个功能强大的 Vue 3 + TypeScript + Element Plus 表格组件，支持内联编辑、分页、搜索、排序等功能。

## 特性

- ✅ **内联编辑** - 支持行内编辑，实时验证
- ✅ **分页功能** - 内置分页组件，支持自定义配置
- ✅ **搜索功能** - 全局搜索，支持多列搜索
- ✅ **排序筛选** - 支持列排序和筛选
- ✅ **选择功能** - 支持单选、多选
- ✅ **树形表格** - 支持树形数据展示
- ✅ **响应式设计** - 适配移动端和桌面端
- ✅ **TypeScript** - 完整的类型定义
- ✅ **主题支持** - 支持深色模式
- ✅ **无障碍访问** - 符合 WCAG 标准

## 基础用法

```vue
<template>
  <FormTable
    :columns="columns"
    v-model:data="tableData"
    v-model:edit-index="editIndex"
    :rules="rules"
    :pagination="pagination"
    :searchable="true"
    :selection="true"
    @add="handleAdd"
    @edit="handleEdit"
    @save="handleSave"
    @delete="handleDelete"
  >
    <template #toolbar-left>
      <el-button type="primary" @click="handleAdd">新增</el-button>
    </template>

    <template #name-edit="{ row }">
      <el-input v-model="row.name" placeholder="请输入姓名" />
    </template>

    <template #operation="{ scope, editIndex, handleEdit, handleSave, handleCancel, handleDelete }">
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

const pagination = {
  currentPage: 1,
  pageSize: 10,
  total: 0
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
| loading | 加载状态 | `boolean` | `false` |
| height | 表格高度 | `number \| string` | - |
| maxHeight | 表格最大高度 | `number \| string` | - |
| stripe | 斑马纹 | `boolean` | `true` |
| border | 边框 | `boolean` | `true` |
| showHeader | 显示表头 | `boolean` | `true` |
| highlightCurrentRow | 高亮当前行 | `boolean` | `true` |
| emptyText | 空数据文本 | `string` | `'暂无数据'` |
| showSummary | 显示合计行 | `boolean` | `false` |
| sumText | 合计行文本 | `string` | `'合计'` |
| summaryMethod | 合计计算方法 | `Function` | - |
| spanMethod | 合并单元格方法 | `Function` | - |
| selectOnIndeterminate | 多选时是否显示半选状态 | `boolean` | `true` |
| indent | 树形表格缩进 | `number` | `16` |
| lazy | 懒加载 | `boolean` | `false` |
| load | 懒加载方法 | `Function` | - |
| treeProps | 树形表格配置 | `Object` | - |
| defaultExpandAll | 默认展开所有行 | `boolean` | `false` |
| defaultExpandedKeys | 默认展开的行的 key 数组 | `any[]` | - |
| currentRowKey | 当前行的 key | `string \| number` | - |
| rowKey | 行数据的 key | `string \| Function` | - |
| emptyIcon | 空数据图标 | `string` | - |
| tooltipEffect | tooltip 主题 | `'dark' \| 'light'` | `'dark'` |
| showOverflowTooltip | 超出隐藏时显示 tooltip | `boolean` | `true` |
| adaptive | 自适应 | `boolean` | `false` |
| tableLayout | 表格布局 | `'fixed' \| 'auto'` | `'fixed'` |
| scrollbarAlwaysOn | 滚动条始终显示 | `boolean` | `false` |
| flexible | 弹性布局 | `boolean` | `false` |
| pagination | 分页配置 | `PaginationConfig \| false` | `false` |
| selection | 显示选择列 | `boolean` | `false` |
| index | 显示索引列 | `boolean` | `false` |
| expand | 显示展开列 | `boolean` | `false` |
| operationWidth | 操作列宽度 | `number \| string` | `180` |
| operationLabel | 操作列标题 | `string` | `'操作'` |
| operationFixed | 操作列固定 | `boolean \| 'left' \| 'right'` | `false` |
| toolbar | 显示工具栏 | `boolean` | `true` |
| searchable | 显示搜索框 | `boolean` | `false` |
| searchPlaceholder | 搜索框占位符 | `string` | `'请输入搜索内容'` |
| searchValue | 搜索值 | `string` | `''` |
| sortable | 全局排序 | `boolean` | `false` |
| filterable | 全局筛选 | `boolean` | `false` |
| resizable | 列宽可调整 | `boolean` | `false` |
| draggable | 行可拖拽 | `boolean` | `false` |
| virtual | 虚拟滚动 | `boolean` | `false` |
| virtualItemSize | 虚拟滚动项高度 | `number` | `54` |
| virtualBufferSize | 虚拟滚动缓冲区大小 | `number` | `5` |

### Column 配置

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| prop | 字段名 | `string` | - |
| label | 列标题 | `string` | - |
| width | 列宽度 | `number \| string` | - |
| minWidth | 最小列宽度 | `number \| string` | - |
| fixed | 固定列 | `boolean \| 'left' \| 'right'` | - |
| sortable | 排序 | `boolean` | - |
| filterable | 筛选 | `boolean` | - |
| align | 对齐方式 | `'left' \| 'center' \| 'right'` | - |
| headerAlign | 表头对齐方式 | `'left' \| 'center' \| 'right'` | - |
| showOverflowTooltip | 超出隐藏时显示 tooltip | `boolean` | - |
| formatter | 格式化函数 | `Function` | - |
| type | 列类型 | `'selection' \| 'index' \| 'expand'` | - |

### PaginationConfig 配置

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| currentPage | 当前页 | `number` | - |
| pageSize | 每页条数 | `number` | - |
| total | 总条数 | `number` | - |
| pageSizes | 每页条数选项 | `number[]` | `[10, 20, 50, 100]` |
| layout | 布局 | `string` | `'total, sizes, prev, pager, next, jumper'` |
| background | 背景色 | `boolean` | `true` |

### Events

| 事件名 | 说明 | 参数 |
|--------|------|------|
| update:data | 数据更新 | `(data: RowData[])` |
| update:editIndex | 编辑索引更新 | `(index: number \| null)` |
| update:searchValue | 搜索值更新 | `(value: string)` |
| row-click | 行点击 | `(row: RowData, column: TableColumnCtx, event: Event)` |
| row-dblclick | 行双击 | `(row: RowData, column: TableColumnCtx, event: Event)` |
| row-contextmenu | 行右键 | `(row: RowData, column: TableColumnCtx, event: Event)` |
| row-mouse-enter | 行鼠标进入 | `(row: RowData, column: TableColumnCtx, event: Event)` |
| row-mouse-leave | 行鼠标离开 | `(row: RowData, column: TableColumnCtx, event: Event)` |
| cell-click | 单元格点击 | `(row: RowData, column: TableColumnCtx, cell: HTMLElement, event: Event)` |
| cell-dblclick | 单元格双击 | `(row: RowData, column: TableColumnCtx, cell: HTMLElement, event: Event)` |
| cell-contextmenu | 单元格右键 | `(row: RowData, column: TableColumnCtx, cell: HTMLElement, event: Event)` |
| cell-mouse-enter | 单元格鼠标进入 | `(row: RowData, column: TableColumnCtx, cell: HTMLElement, event: Event)` |
| cell-mouse-leave | 单元格鼠标离开 | `(row: RowData, column: TableColumnCtx, cell: HTMLElement, event: Event)` |
| header-click | 表头点击 | `(column: TableColumnCtx, event: Event)` |
| header-contextmenu | 表头右键 | `(column: TableColumnCtx, event: Event)` |
| sort-change | 排序变化 | `({ column: TableColumnCtx, prop: string, order: string })` |
| filter-change | 筛选变化 | `(filters: Record<string, any[]>)` |
| current-change | 当前行变化 | `(currentRow: RowData, oldCurrentRow: RowData)` |
| header-dragend | 表头拖拽结束 | `(newWidth: number, oldWidth: number, column: TableColumnCtx)` |
| expand-change | 展开行变化 | `(row: RowData, expanded: boolean)` |
| select | 选择行 | `(selection: RowData[], row: RowData)` |
| select-all | 全选 | `(selection: RowData[])` |
| selection-change | 选择变化 | `(selection: RowData[])` |
| pagination-change | 分页变化 | `(page: number)` |
| size-change | 每页条数变化 | `(size: number)` |
| search | 搜索 | `(value: string)` |
| add | 新增 | - |
| edit | 编辑 | `(row: RowData, index: number)` |
| save | 保存 | `(row: RowData, index: number)` |
| cancel | 取消 | `(row: RowData, index: number)` |
| delete | 删除 | `(row: RowData, index: number)` |

### Slots

| 插槽名 | 说明 | 参数 |
|--------|------|------|
| toolbar-left | 工具栏左侧 | - |
| toolbar-right | 工具栏右侧 | - |
| {prop}-edit | 列编辑插槽 | `{ row, column, index, editIndex }` |
| {prop}-cell | 列显示插槽 | `{ row, column, index, editIndex }` |
| operation | 操作列插槽 | `{ scope, editIndex, handleEdit, handleSave, handleCancel, handleDelete }` |
| expand | 展开行插槽 | `{ row, column, index }` |
| selectable | 选择列插槽 | `{ row, index }` |
| empty | 空状态插槽 | - |

### Methods

| 方法名 | 说明 | 参数 |
|--------|------|------|
| validate | 验证表单 | - |
| resetFields | 重置表单 | - |
| clearValidate | 清除验证 | - |
| clearSelection | 清除选择 | - |
| toggleRowSelection | 切换行选择 | `(row: RowData, selected?: boolean)` |
| toggleAllSelection | 切换全选 | - |
| setCurrentRow | 设置当前行 | `(row: RowData)` |
| clearSort | 清除排序 | - |
| clearFilter | 清除筛选 | `(columnKeys?: string[])` |
| doLayout | 重新布局 | - |
| sort | 排序 | `(prop: string, order: string)` |
| scrollTo | 滚动到指定位置 | `(options: ScrollToOptions \| number, yCoord?: number)` |
| setScrollTop | 设置垂直滚动位置 | `(top: number)` |
| setScrollLeft | 设置水平滚动位置 | `(left: number)` |
| handleAdd | 新增处理 | - |
| handleEdit | 编辑处理 | `(row: RowData, index: number)` |
| handleSave | 保存处理 | `(row: RowData, index: number)` |
| handleCancel | 取消处理 | `(row: RowData, index: number)` |
| handleDelete | 删除处理 | `(row: RowData, index: number)` |
| handleSearch | 搜索处理 | - |
| handleClearSearch | 清除搜索 | - |

## 高级用法

### 树形表格

```vue
<template>
  <FormTable
    :columns="columns"
    v-model:data="treeData"
    :tree-props="{ children: 'children', hasChildren: 'hasChildren' }"
    :default-expand-all="true"
  />
</template>
```

### 自定义验证

```vue
<script setup lang="ts">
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
</script>
```

### 自定义格式化

```vue
<script setup lang="ts">
const columns = [
  {
    prop: 'status',
    label: '状态',
    formatter: (row: any, column: any, cellValue: any) => {
      return cellValue === 'active' ? '启用' : '禁用'
    }
  }
]
</script>
```

## 样式定制

组件支持通过 CSS 变量进行样式定制：

```css
.form-table-container {
  --el-color-primary: #409eff;
  --el-color-success: #67c23a;
  --el-color-warning: #e6a23c;
  --el-color-danger: #f56c6c;
  --el-color-info: #909399;
}
```

## 注意事项

1. 使用 `v-model:data` 进行双向数据绑定
2. 使用 `v-model:editIndex` 控制编辑状态
3. 编辑插槽命名格式：`{prop}-edit`
4. 显示插槽命名格式：`{prop}-cell`
5. 操作列插槽名固定为 `operation`
6. 表单验证规则支持 Element Plus 的所有验证规则
7. 分页配置为 `false` 时禁用分页功能
8. 搜索功能会过滤所有列的数据
9. 树形表格需要配置 `treeProps` 属性
10. 虚拟滚动适用于大数据量场景

## 更新日志

### v2.0.0
- 重构组件架构，提升性能
- 新增分页、搜索、排序功能
- 支持树形表格
- 完善 TypeScript 类型定义
- 优化响应式设计
- 新增深色模式支持
- 增强无障碍访问支持
