<script setup lang="ts">
import { ElForm, ElFormItem, ElTable, ElTableColumn, ElInput, ElButton } from 'element-plus'
import { reactive, ref } from 'vue'

const form = reactive({
  data: [
    { id: 1, name: '', age: '', phone: '', show: true }
  ]
})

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

const formRef = ref()

// 校验指定行的字段
const validateField = async (index: number) => {
  let result = true
  const fields = ['name', 'age', 'phone']
  
  // 先清除之前的验证状态
  fields.forEach(field => {
    formRef.value?.clearValidate(`data.${index}.${field}`)
  })
  
  // 然后进行验证
  for (const field of fields) {
    try {
      await formRef.value?.validateField(`data.${index}.${field}`)
    } catch (error) {
      result = false
    }
  }
  
  return result
}

// 重置指定行的校验字段
const reset = (index: number) => {
  const fields = ['name', 'age', 'phone']
  fields.forEach(field => {
    formRef.value?.clearValidate(`data.${index}.${field}`)
  })
}

// 保存
const save = async (index: number, row: any) => {
  if (!(await validateField(index))) return
  row.show = false
}

// 新增行
const addRow = async () => {
  // 检查当前是否有正在编辑的行，如果有则先保存
  const editingIndex = form.data.findIndex(item => item.show)
  if (editingIndex !== -1) {
    if (!(await validateField(editingIndex))) return
    form.data[editingIndex].show = false
  }
  
  // 添加新行
  const newId = Math.max(...form.data.map(item => item.id)) + 1
  form.data.push({
    id: newId,
    name: '',
    age: '',
    phone: '',
    show: true
  })
}

// 编辑
const edit = (row: any) => {
  // 检查当前是否有正在编辑的行，如果有则先保存
  const editingIndex = form.data.findIndex(item => item.show)
  if (editingIndex !== -1) {
    form.data[editingIndex].show = false
  }
  row.show = true
}

// 取消编辑
const cancelEdit = (row: any) => {
  // 重置表单验证状态
  const index = form.data.findIndex(item => item === row)
  if (index !== -1) {
    reset(index)
  }
  row.show = false
}

// 删除
const delRow = (index: number) => {
  if (form.data.length > 1) {
    form.data.splice(index, 1)
  } else {
    // 如果只剩一行，重置为初始状态
    form.data = [{
      id: 1,
      name: '',
      age: '',
      phone: '',
      show: true
    }]
  }
}
</script>

<template>
  <div id="app">
    <div >
      <el-button type="primary" size="small" @click="addRow">新增</el-button>
    </div>
    <el-form ref="formRef" :model="form" :rules="rules" :inline="true">
      <el-table border :data="form.data">
        <el-table-column align="center" prop="id" label="序号" width="55">
        </el-table-column>
        <el-table-column align="center" prop="name" label="姓名">
          <template #default="scope">
            <el-form-item :prop="`data.${scope.$index}.name`" :rules="rules.name"
                v-if="scope.row.show">
              <el-input v-model="scope.row.name" placeholder="请输入" clearable>
              </el-input>
            </el-form-item>
            <div v-if="!scope.row.show">{{scope.row.name}}</div>
          </template>
        </el-table-column>
        <el-table-column align="center" prop="age" label="年龄">
          <template #default="scope">
            <el-form-item :prop="`data.${scope.$index}.age`" :rules="rules.age" v-if="scope.row.show">
              <el-input v-model="scope.row.age" placeholder="请输入" clearable>
              </el-input>
            </el-form-item>
            <div v-if="!scope.row.show">{{scope.row.age}}</div>
          </template>
        </el-table-column>
        <el-table-column align="center" prop="phone" label="联系方式">
          <template #default="scope">
            <el-form-item :prop="`data.${scope.$index}.phone`" :rules="rules.phone"
                v-if="scope.row.show">
              <el-input v-model="scope.row.phone" placeholder="请输入" clearable>
              </el-input>
            </el-form-item>
            <div v-if="!scope.row.show">{{scope.row.phone}}</div>
          </template>
        </el-table-column>
        <el-table-column label="操作" align="center" width="200" fixed="right">
          <template #default="scope">
            <!-- 编辑状态下的按钮 -->
            <template v-if="scope.row.show">
              <el-button type="primary" size="small" @click="save(scope.$index, scope.row)">保存</el-button>
              <el-button type="info" size="small" @click="cancelEdit(scope.row)">取消</el-button>
            </template>
            <!-- 正常状态下的按钮 -->
            <template v-else>
              <el-button type="primary" size="small" @click="edit(scope.row)">编辑</el-button>
              <el-button type="danger" size="small" @click="delRow(scope.$index)">删除</el-button>
            </template>
          </template>
        </el-table-column>
      </el-table>
    </el-form>
  </div>
</template>

<style>
</style>