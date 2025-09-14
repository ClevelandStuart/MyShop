<script setup lang="ts">
import { ElButton, ElMessage } from 'element-plus'
import { reactive, ref } from 'vue'
import FormTable from './FormTable.vue'

// 表单数据
const form = reactive({
  data: [
    { id: 1, name: '', age: '', phone: '', _editing: true },
    { id: 2, name: '李四', age: 30, phone: '13800138001', _editing: false }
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

// 验证第一行
const validateFirstRow = async () => {
  const result = await formTableRef.value?.validateField(0)
  if (result) {
    ElMessage.success('验证通过')
  } else {
    ElMessage.error('验证失败')
  }
}

// 验证所有
const validateAll = async () => {
  try {
    await formTableRef.value?.formRef.validate()
    ElMessage.success('所有验证通过')
  } catch (error) {
    ElMessage.error('验证失败')
  }
}

// 清除验证
const clearValidation = () => {
  formTableRef.value?.clearAllValidate()
  ElMessage.info('已清除所有验证')
}

// 验证事件处理
const onValidate = (index: number, result: boolean) => {
  console.log(`第${index + 1}行验证结果:`, result)
}

// 字段变化事件处理
const onFieldChange = (index: number, field: string, value: any) => {
  console.log(`第${index + 1}行 ${field} 字段值变化:`, value)
}
</script>

<template>
  <div>
    <h2>FormTable 验证测试</h2>
    <div style="margin-bottom: 16px;">
      <el-button type="primary" @click="validateFirstRow">验证第一行</el-button>
      <el-button type="success" @click="validateAll">验证所有</el-button>
      <el-button type="info" @click="clearValidation">清除验证</el-button>
    </div>
    
    <FormTable
      ref="formTableRef"
      :form="form"
      :rules="rules"
      :columns="columns"
      :show-index="true"
      border
      stripe
      height="300"
      @validate="onValidate"
      @field-change="onFieldChange"
    >
      <!-- 操作列插槽 -->
      <template #operation="{ row, $index }">
        <div style="display: flex; gap: 8px; justify-content: center;">
          <el-button type="primary" size="small" @click="formTableRef?.validateField($index)" style="width: 120px;">
            验证此行
          </el-button>
        </div>
      </template>
    </FormTable>
    
    <div style="margin-top: 16px;">
      <h3>测试说明：</h3>
      <ul>
        <li>第一行是编辑状态，所有字段为空，应该验证失败</li>
        <li>第二行是显示状态，有数据，不会触发验证</li>
        <li>点击"验证第一行"应该显示验证失败</li>
        <li>点击"验证所有"应该显示验证失败</li>
        <li>点击"验证此行"按钮可以验证对应行</li>
      </ul>
    </div>
  </div>
</template>

<style scoped>
ul {
  text-align: left;
  max-width: 600px;
  margin: 0 auto;
}
</style>
