<script setup lang="ts">
import { ElButton, ElMessage, ElInput } from 'element-plus'
import { reactive, ref } from 'vue'
import FormTable1 from './FormTable1.vue'

// 表单数据
const form = reactive({
  data: [
    { id: 1, name: '张三', age: 25, phone: '13800138000' },
    { id: 2, name: '李四', age: 30, phone: '13800138001' }
  ]
})

// 验证规则
const rules = reactive({
  name: [{ 
    required: true, 
    message: '请输入姓名！', 
    trigger: 'blur'
  }],
  age: [{ 
    required: true, 
    message: '请输入年龄！', 
    trigger: 'blur'
  }],
  phone: [{ 
    required: true, 
    message: '请输入联系方式！', 
    trigger: 'blur'
  }],
})

// 列配置
const columns = [
  { 
    prop: 'name', 
    label: '姓名', 
    width: 180,
    placeholder: '请输入姓名'
  },
  { 
    prop: 'age', 
    label: '年龄', 
    width: 150,
    placeholder: '请输入年龄',
  },
  { 
    prop: 'phone', 
    label: '联系方式', 
    width: 200,
    placeholder: '请输入联系方式'
  }
]

const formTableRef = ref()

const editIndex = ref(-1)

// 编辑行
const editRow = (index: number) => {
  if (editIndex.value !== -1) {
    ElMessage.warning('请先完成当前编辑')
    return
  }
  editIndex.value = index
  ElMessage.info('进入编辑模式')
}

// 保存行
const saveRow = async (index: number) => {
  const result = await formTableRef.value?.validateField(index)
  if (result) {
    editIndex.value = -1
    ElMessage.success('保存成功')
  } else {
    ElMessage.error('请检查输入内容')
  }
}

// 取消编辑
const cancelRow = () => {
  if (editIndex.value !== -1) {
    formTableRef.value?.clearValidate(editIndex.value)
  }
  editIndex.value = -1
  ElMessage.info('已取消编辑')
}

// 删除行
const deleteRow = (index: number) => {
  if (form.data.length > 1) {
    form.data.splice(index, 1)
    if (editIndex.value === index) {
      editIndex.value = -1
    } else if (editIndex.value > index) {
      editIndex.value--
    }
    ElMessage.success('删除成功')
  } else {
    ElMessage.warning('至少保留一行数据')
  }
}

// 新增行
const addRow = async () => {
  if (editIndex.value !== -1) {
    const result = await formTableRef.value?.validateField(editIndex.value)
    if (!result) {
      ElMessage.error('请先完成当前编辑')
      return
    }
    editIndex.value = -1
  }
  
  const newId = Math.max(...form.data.map(item => item.id)) + 1
  form.data.push({
    id: newId,
    name: '',
    age: 0,
    phone: ''
  })
  editIndex.value = form.data.length - 1
  ElMessage.success('新增行成功，已进入编辑模式')
}

// 验证事件处理
const onValidate = (index: number, result: boolean) => {
  console.log(`第${index + 1}行验证结果:`, result)
  if (result) {
    ElMessage.success(`第${index + 1}行验证通过`)
  } else {
    ElMessage.error(`第${index + 1}行验证失败`)
  }
}

// 字段变化事件处理
const onFieldChange = (index: number, field: string, value: any) => {
  console.log(`第${index + 1}行 ${field} 字段值变化:`, value)
}

// 表单更新事件处理
const onFormUpdate = (newForm: any) => {
  console.log('表单数据更新:', newForm)
}
</script>

<template>
  <div>
    <h2>FormTable1 测试</h2>
    <div style="margin-bottom: 16px;">
      <el-button type="primary" @click="addRow">新增</el-button>
      <el-button type="info" @click="formTableRef?.clearAllValidate()">清除所有验证</el-button>
    </div>
    
    <FormTable1
      ref="formTableRef"
      :form="form"
      :rules="rules"
      :columns="columns"
      :show-index="true"
      border
      stripe
      height="400"
      :row-class-name="({ rowIndex }: { rowIndex: number }) => editIndex === rowIndex ? 'editing' : ''"
      @validate="onValidate"
      @field-change="onFieldChange"
      @update:form="onFormUpdate"
    >
      <!-- 姓名列插槽 - 自定义输入框 -->
      <template #name="{ row, $index }">
        <el-input
          v-if="editIndex === $index"
          v-model="row.name" 
          placeholder="请输入姓名"
          clearable
          @input="onFieldChange($index, 'name', row.name)"
        />
        <div v-else>{{ row.name }}</div>
      </template>
      
      <!-- 年龄列插槽 - 数字输入框 -->
      <template #age="{ row, $index }">
        <el-input
          v-if="editIndex === $index" 
          v-model.number="row.age" 
          type="number"
          placeholder="请输入年龄"
          clearable
          @input="onFieldChange($index, 'age', row.age)"
        />
        <div v-else>{{ row.age }}</div>
      </template>
      
      <!-- 联系方式列插槽 - 自定义输入框 -->
      <template #phone="{ row, $index }">
        <el-input
          v-if="editIndex === $index"
          v-model="row.phone" 
          placeholder="请输入联系方式"
          clearable
          @input="onFieldChange($index, 'phone', row.phone)"
        />
        <div v-else>{{ row.phone }}</div>
      </template>
      
      <!-- 操作列插槽 -->
      <template #operation="{ $index }">
        <div style="display: flex; gap: 8px; justify-content: center;">
          <template v-if="editIndex === $index">
            <el-button type="primary" size="small" @click="saveRow($index)" style="width: 120px;">保存</el-button>
            <el-button type="info" size="small" @click="cancelRow()" style="width: 120px;">取消</el-button>
          </template>
          <template v-else>
            <el-button type="primary" size="small" @click="editRow($index)" style="width: 120px;">编辑</el-button>
            <el-button type="danger" size="small" @click="deleteRow($index)" style="width: 120px;">删除</el-button>
          </template>
        </div>
      </template>
    </FormTable1>
    
    <div style="margin-top: 16px;">
      <h3>当前数据：</h3>
      <pre>{{ JSON.stringify(form, null, 2) }}</pre>
    </div>
  </div>
</template>

<style scoped>
pre {
  background: #f5f5f5;
  padding: 12px;
  border-radius: 4px;
  font-size: 12px;
}

/* 表格容器样式 */
:deep(.el-table) {
  border-radius: 8px;
  overflow: hidden;
}

/* 表格头部样式 */
:deep(.el-table__header) {
  background-color: #fafafa;
}

/* 表格行悬停效果 */
:deep(.el-table__body tr:hover > td) {
  background-color: #f5f7fa;
}

/* 编辑状态下的行样式 */
:deep(.el-table__body tr.editing > td) {
  background-color: #f0f9ff;
  border-color: #409eff;
}

/* 输入框在编辑状态下的样式优化 */
:deep(.el-table .el-input__wrapper) {
  border-radius: 4px;
  transition: all 0.3s ease;
}

:deep(.el-table .el-input__wrapper:hover) {
  border-color: #c0c4cc;
}

:deep(.el-table .el-input__wrapper.is-focus) {
  border-color: #409eff;
  box-shadow: 0 0 0 2px rgba(64, 158, 255, 0.2);
}

/* 错误状态下的输入框样式 */
:deep(.el-table .el-input.is-error .el-input__wrapper) {
  border-color: #f56c6c;
}

:deep(.el-table .el-input.is-error .el-input__wrapper:hover) {
  border-color: #f56c6c;
}

:deep(.el-table .el-input.is-error .el-input__wrapper.is-focus) {
  border-color: #f56c6c;
  box-shadow: 0 0 0 2px rgba(245, 108, 108, 0.2);
}

/* 操作按钮样式优化 */
:deep(.el-table .el-button) {
  margin: 0;
  border-radius: 4px;
  font-weight: 500;
  transition: all 0.3s ease;
}

/* 操作列按钮容器样式 */
:deep(.el-table .cell > div) {
  display: flex;
  gap: 8px;
  justify-content: center;
  align-items: center;
  flex-wrap: nowrap;
}

/* 表格单元格内容样式 */
:deep(.el-table .cell) {
  padding: 12px 16px;
  line-height: 1.5;
}

/* 数字输入框样式 */
:deep(.el-table .el-input-number) {
  width: 100%;
}

:deep(.el-table .el-input-number .el-input__wrapper) {
  width: 100%;
}

/* 响应式设计 */
@media (max-width: 768px) {
  :deep(.el-table .cell) {
    padding: 8px 12px;
  }
  
  :deep(.el-table .el-button) {
    padding: 4px 8px;
    font-size: 12px;
  }
}
</style>
