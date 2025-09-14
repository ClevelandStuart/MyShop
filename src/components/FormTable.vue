<script setup lang="ts">
import { ElForm, ElFormItem, ElTable, ElTableColumn, ElInput } from 'element-plus'
import { ref, computed } from 'vue'
import type { FormInstance, FormRules, TableColumnCtx } from 'element-plus'

// 类型定义
interface RowData {
  [key: string]: any
}

interface Column extends Partial<TableColumnCtx<any>> {
  prop: string
  label: string
  placeholder?: string
  type?: 'text' | 'number' | 'textarea'
}

interface FormData {
  data: RowData[]
}

// Props 定义 - 最小化自定义属性，最大化继承
interface Props {
  form: FormData
  rules: FormRules
  columns: Column[]
  showIndex?: boolean
  modelKey?: string
}

const props = withDefaults(defineProps<Props>(), {
  showIndex: false,
  modelKey: 'data'
})

// Emits 定义 - 最小化自定义事件
const emit = defineEmits<{
  'validate': [index: number, result: boolean]
  'field-change': [index: number, field: string, value: any]
}>()

// Refs
const formRef = ref<FormInstance>()

// 计算属性：构建表单模型 - 使用扁平结构
const formModel = computed(() => {
  const model: any = {}
  props.form.data.forEach((row, index) => {
    props.columns.forEach(col => {
      model[`${props.modelKey}.${index}.${col.prop}`] = row[col.prop]
    })
  })
  return model
})

// 暴露方法 - 简化并优化
const validateField = async (index: number) => {
  let result = true
  const fieldNames = props.columns.map(col => col.prop)
  
  // 清除之前的验证状态
  fieldNames.forEach(field => {
    formRef.value?.clearValidate(`${props.modelKey}.${index}.${field}`)
  })
  
  // 进行验证
  for (const field of fieldNames) {
    try {
      await formRef.value?.validateField(`${props.modelKey}.${index}.${field}`)
    } catch (error) {
      result = false
    }
  }
  
  emit('validate', index, result)
  return result
}

const clearValidate = (index: number) => {
  const fieldNames = props.columns.map(col => col.prop)
  fieldNames.forEach(field => {
    formRef.value?.clearValidate(`${props.modelKey}.${index}.${field}`)
  })
}

const clearAllValidate = () => {
  formRef.value?.clearValidate()
}

// 暴露方法给父组件
defineExpose({
  validateField,
  clearValidate,
  clearAllValidate,
  formRef
})
</script>

<template>
  <el-form ref="formRef" :model="formModel" :rules="rules" :inline="true" v-bind="$attrs">
    <el-table :data="form.data" v-bind="$attrs">
      <!-- 序号列 -->
      <el-table-column 
        v-if="showIndex"
        type="index"
        align="center"
      />

      <!-- 动态列 -->
      <el-table-column
        v-for="col in columns"
        :key="col.prop"
        v-bind="col"
      >
        <template #default="scope">
          <!-- 如果提供了该列的插槽，则显示插槽内容 -->
          <template v-if="$slots[col.prop]">
            <!-- 编辑状态：显示表单项 -->
            <el-form-item 
              :prop="`${modelKey}.${scope.$index}.${col.prop}`" 
              :rules="rules[col.prop]"
              v-if="scope.row._editing"
            >
              <slot :name="col.prop" v-bind="{ ...scope, col }" />
            </el-form-item>
            <!-- 显示状态：显示插槽内容 -->
            <slot v-else :name="col.prop" v-bind="{ ...scope, col }" />
          </template>
          <!-- 否则显示默认的表单编辑/显示逻辑 -->
          <template v-else>
            <!-- 编辑状态：显示表单项 -->
            <el-form-item 
              :prop="`${modelKey}.${scope.$index}.${col.prop}`" 
              :rules="rules[col.prop]"
              v-if="scope.row._editing"
            >
              <slot name="form-item" v-bind="{ ...scope, col }">
                <!-- 默认输入框 -->
                <el-input 
                  v-model="scope.row[col.prop]" 
                  :placeholder="col.placeholder || '请输入'"
                  :type="col.type || 'text'"
                  clearable
                  @input="emit('field-change', scope.$index, col.prop, scope.row[col.prop])"
                />
              </slot>
            </el-form-item>
            <!-- 显示状态：显示文本 -->
            <span v-else>{{ scope.row[col.prop] }}</span>
          </template>
        </template>
      </el-table-column>

      <!-- 操作列 -->
      <el-table-column 
        v-if="$slots.operation" 
        label="操作"
        align="center"
        width="260"
        fixed="right"
      >
        <template #default="scope">
          <slot name="operation" v-bind="scope" />
        </template>
      </el-table-column>
    </el-table>
  </el-form>
</template>

<style scoped>
/* 表单项在表格中的基础样式 */
.el-form-item {
  margin-bottom: 0;
}

.el-form-item :deep(.el-form-item__content) {
  margin-left: 0 !important;
  width: 100%;
}

/* 输入框占满宽度 */
.el-input {
  width: 100%;
}

/* 表格单元格样式 - 支持错误信息显示 */
:deep(.el-table .cell) {
  padding: 8px 12px;
  min-height: 40px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

/* 表格行支持动态高度 */
:deep(.el-table tbody tr) {
  height: auto;
}

/* 表单项在表格中的样式 */
:deep(.el-table .el-form-item) {
  margin-bottom: 0;
  width: 100%;
}

/* 错误信息在表格中的显示 */
:deep(.el-table .el-form-item__error) {
  position: static;
  color: #f56c6c;
  font-size: 12px;
  line-height: 1.4;
  padding-top: 4px;
  margin: 0;
  display: block;
  white-space: normal;
  word-wrap: break-word;
  max-width: 100%;
}

/* 当有错误信息时，增加单元格高度 */
:deep(.el-table .el-form-item.is-error .cell) {
  min-height: 60px;
  padding-bottom: 8px;
}
</style>