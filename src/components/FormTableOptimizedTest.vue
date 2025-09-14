<script setup lang="ts">
import { ElButton, ElMessage, ElInput } from 'element-plus'
import { reactive, ref } from 'vue'
import FormTable from './FormTable.vue'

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
    type: 'number' as const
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
  // 设置编辑状态
  form.data.forEach((row, i) => {
    row._editing = i === index
  })
  editIndex.value = index
  ElMessage.info('进入编辑模式')
}

// 保存行
const saveRow = async (index: number) => {
  const result = await formTableRef.value?.validateField(index)
  if (result) {
    form.data[index]._editing = false
    editIndex.value = -1
    ElMessage.success('保存成功')
  } else {
    ElMessage.error('请检查输入内容')
  }
}

// 取消编辑
const cancelRow = (index: number) => {
  form.data[index]._editing = false
  formTableRef.value?.clearValidate(index)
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
    form.data[editIndex.value]._editing = false
    editIndex.value = -1
  }
  
  const newId = Math.max(...form.data.map(item => item.id)) + 1
  form.data.push({
    id: newId,
    name: '',
    age: 0,
    phone: '',
    _editing: true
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
</script>

<template>
  <div>
    <h2>FormTable 优化测试</h2>
    <div style="margin-bottom: 16px;">
      <el-button type="primary" @click="addRow">新增</el-button>
      <el-button type="info" @click="formTableRef?.clearAllValidate()">清除所有验证</el-button>
    </div>
    
    <FormTable
      ref="formTableRef"
      :form="form"
      :rules="rules"
      :columns="columns"
      :show-index="true"
      border
      stripe
      height="400"
      @validate="onValidate"
      @field-change="onFieldChange"
    >
      <!-- 姓名列插槽 - 自定义输入框 -->
      <template #name="{ row, $index, col }">
        <el-input
          v-model="row.name" 
          :placeholder="col.placeholder"
          clearable
          @input="onFieldChange($index, 'name', row.name)"
        />
      </template>
      
      <!-- 年龄列插槽 - 数字输入框 -->
      <template #age="{ row, $index, col }">
        <el-input
          v-model.number="row.age" 
          type="number"
          :placeholder="col.placeholder"
          clearable
          @input="onFieldChange($index, 'age', row.age)"
        />
      </template>
      
      <!-- 联系方式列插槽 - 自定义输入框 -->
      <template #phone="{ row, $index, col }">
        <el-input
          v-model="row.phone" 
          :placeholder="col.placeholder"
          clearable
          @input="onFieldChange($index, 'phone', row.phone)"
        />
      </template>
      
      <!-- 操作列插槽 -->
      <template #operation="{ row, $index }">
        <div style="display: flex; gap: 8px; justify-content: center;">
          <template v-if="row._editing">
            <el-button type="primary" size="small" @click="saveRow($index)" style="width: 120px;">保存</el-button>
            <el-button type="info" size="small" @click="cancelRow($index)" style="width: 120px;">取消</el-button>
          </template>
          <template v-else>
            <el-button type="primary" size="small" @click="editRow($index)" style="width: 120px;">编辑</el-button>
            <el-button type="danger" size="small" @click="deleteRow($index)" style="width: 120px;">删除</el-button>
          </template>
        </div>
      </template>
    </FormTable>
    
    <div style="margin-top: 16px;">
      <h3>当前数据：</h3>
      <pre>{{ JSON.stringify(form, null, 2) }}</pre>
      <p>当前编辑行索引: {{ editIndex }}</p>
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
</style>
