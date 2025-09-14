<template>
  <div class="validation-test">
    <h2>表单验证测试</h2>
    
    <FormTable
      ref="formTableRef"
      :columns="columns"
      v-model:data="data"
      v-model:edit-index="editIndex"
      :rules="validationRules"
      stripe
      border
    >
      <!-- 姓名编辑 -->
      <template #name-edit="{ row }">
        <el-input v-model="row.name" placeholder="请输入姓名" />
      </template>
      
      <!-- 年龄编辑 -->
      <template #age-edit="{ row }">
        <el-input-number v-model="row.age" :min="0" :max="120" />
      </template>
      
      <!-- 邮箱编辑 -->
      <template #email-edit="{ row }">
        <el-input v-model="row.email" placeholder="请输入邮箱" />
      </template>
      
      <!-- 操作列 -->
      <template #operation="{ scope, editIndex }">
        <div class="operation-buttons">
          <template v-if="editIndex === scope.$index">
            <el-button 
              type="primary" 
              size="small" 
              @click="handleSave(scope.row, scope.$index)"
            >
              保存
            </el-button>
            <el-button 
              size="small" 
              @click="handleCancel(scope.row, scope.$index)"
            >
              取消
            </el-button>
          </template>
          <template v-else>
            <el-button 
              type="primary" 
              size="small" 
              @click="handleEdit(scope.row, scope.$index)"
            >
              编辑
            </el-button>
            <el-button 
              type="danger" 
              size="small" 
              @click="handleDelete(scope.row, scope.$index)"
            >
              删除
            </el-button>
          </template>
        </div>
      </template>
    </FormTable>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { ElMessage } from 'element-plus'
import FormTable from './FormTable.vue'

const data = ref([
  { id: 1, name: '张三', age: 25, email: 'zhangsan@example.com' },
  { id: 2, name: '李四', age: 30, email: 'lisi@example.com' }
])

const editIndex = ref<number | null>(null)
const formTableRef = ref()

// 验证规则
const validationRules = {
  name: [
    { required: true, message: '请输入姓名', trigger: 'blur' },
    { min: 2, max: 10, message: '姓名长度在 2 到 10 个字符', trigger: 'blur' }
  ],
  age: [
    { required: true, message: '请输入年龄', trigger: 'blur' },
    { type: 'number', min: 1, max: 120, message: '年龄必须在 1 到 120 之间', trigger: 'blur' }
  ],
  email: [
    { required: true, message: '请输入邮箱', trigger: 'blur' },
    { type: 'email', message: '请输入正确的邮箱格式', trigger: 'blur' }
  ]
}

const columns = [
  { prop: 'name', label: '姓名', width: 120 },
  { prop: 'age', label: '年龄', width: 100 },
  { prop: 'email', label: '邮箱', width: 200 }
]

const handleEdit = (row: any, index: number) => {
  editIndex.value = index
  ElMessage.info(`编辑用户: ${row.name}`)
}

const handleSave = async (row: any, _index: number) => {
  try {
    // 验证表单
    await formTableRef.value?.validate()
    editIndex.value = null
    ElMessage.success(`保存用户: ${row.name}`)
  } catch (error) {
    ElMessage.error('请检查输入内容')
  }
}

const handleCancel = (_row: any, _index: number) => {
  editIndex.value = null
  ElMessage.info('取消编辑')
}

const handleDelete = (row: any, index: number) => {
  data.value.splice(index, 1)
  ElMessage.success(`删除用户: ${row.name}`)
}
</script>

<style scoped>
.validation-test {
  padding: 20px;
}

.operation-buttons {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}
</style>
