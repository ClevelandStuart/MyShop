<script setup lang="ts">
import { ref } from 'vue'
import FormTable from './FormTable.vue'
import { ElButton, ElInput } from 'element-plus'
import type { FormInstance } from 'element-plus'

interface TableItem {
  name: string
  age: number | string
}

const formRef = ref<FormInstance>()
const editIndex = ref<number | null>(null)
const tableData = ref<TableItem[]>([
  { name: 'Tom', age: 18 },
  { name: 'Jerry', age: 20 }
])

const columns = [
  { prop: 'name', label: '姓名', width: 180 },
  { prop: 'age', label: '年龄', width: 120 },
]

const rules = {
  'data.*.name': [{ required: true, message: '请输入姓名', trigger: 'blur' }],
  'data.*.age': [{ required: true, message: '请输入年龄', trigger: 'blur' }],
}

const handleAdd = () => {
  tableData.value.push({ name: '', age: '' })
  editIndex.value = tableData.value.length - 1
}

const handleEdit = (index: number) => {
  editIndex.value = index
}

const handleSave = async () => {
  try {
    await formRef.value?.validate()
    editIndex.value = null
  } catch (error) {
    console.error('验证失败:', error)
  }
}

const handleCancel = () => {
  formRef.value?.resetFields()
  editIndex.value = null
}

const handleDelete = (index: number) => {
  tableData.value.splice(index, 1)
}
</script>

<template>
  <div class="hello-world-container">
    <FormTable
      ref="formRef"
      :columns="columns"
      v-model:data="tableData"
      v-model:edit-index="editIndex"
      :rules="rules"
    >
      <template #toolbar>
        <el-button type="primary" @click="handleAdd">新增</el-button>
      </template>

      <template #editCell="{ scope, col }">
        <el-input 
          v-model="scope.row[col.prop]"
          placeholder="请输入"
          clearable
        />
      </template>

      <template #cell="{ scope, col }">
        {{ scope.row[col.prop] }}
      </template>

      <template #operation="{ scope }">
        <template v-if="editIndex === scope.$index">
          <el-button type="primary" size="small" @click="handleSave">保存</el-button>
          <el-button size="small" @click="handleCancel">取消</el-button>
        </template>
        <template v-else>
          <el-button type="primary" size="small" @click="handleEdit(scope.$index)">编辑</el-button>
          <el-button type="danger" size="small" @click="handleDelete(scope.$index)">删除</el-button>
        </template>
      </template>
    </FormTable>
  </div>
</template>

<style scoped>
.hello-world-container {
  padding: 20px;
}
</style>