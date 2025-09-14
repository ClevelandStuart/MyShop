<template>
  <el-table ref="tableRef" v-bind="$attrs" :data="tableData" @selection-change="handleSelectionChange"
    :row-key="rowKey">
    <!-- 选择列 -->
    <el-table-column v-if="selectable" type="selection" width="55" align="center" fixed="left" />

    <!-- 序号列 -->
    <el-table-column v-if="showIndex" type="index" width="55" label="序号" align="center" />

    <!-- 展开列 -->
    <el-table-column v-if="expandable" type="expand" width="55" align="center">
      <template #default="scope">
        <slot name="expand" v-bind="scope" />
      </template>
    </el-table-column>

    <!-- 动态列 -->
    <el-table-column v-for="col in columns" :key="col.prop" v-bind="col">
      <template #header="scope" v-if="$slots[`${col.prop}-header`]">
        <slot :name="`${col.prop}-header`" v-bind="scope" />
      </template>
      <template #default="scope">
        <slot v-if="$slots[col.prop]" :name="col.prop" v-bind="scope" />
        <span v-else>{{ scope.row[col.prop] }}</span>
      </template>
    </el-table-column>

    <!-- 操作列 -->
    <el-table-column v-if="$slots.operation" label="操作" :width="operationWidth" :fixed="operationFixed" align="center">
      <template #default="scope">
        <slot name="operation" v-bind="scope" />
      </template>
    </el-table-column>
  </el-table>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import type { TableInstance, TableColumnCtx } from 'element-plus'
import { ElTable, ElTableColumn } from 'element-plus'

// 类型定义
interface RowData {
  [key: string]: any
}

interface Column {
  prop: string
  label: string
  width?: number
  minWidth?: number
  sortable?: boolean | 'custom'
  align?: 'left' | 'center' | 'right'
  headerAlign?: 'left' | 'center' | 'right'
  fixed?: boolean | 'left' | 'right'
  formatter?: (row: any, column: TableColumnCtx<any>, cellValue: any, index: number) => string
  showOverflowTooltip?: boolean
  [key: string]: any
}

interface ExtendedTableInstance extends TableInstance {
  setExpandRowKeys: (rowKeys: string[]) => void
}

// Props 定义
interface Props {
  tableData: RowData[]
  columns: Column[]
  selectable?: boolean
  showIndex?: boolean
  expandable?: boolean
  operationWidth?: number | string
  operationFixed?: boolean | 'left' | 'right'
  rowKey?: string | ((row: RowData) => string)
}

withDefaults(defineProps<Props>(), {
  selectable: false,
  showIndex: false,
  expandable: false,
  operationWidth: 150,
  operationFixed: false,
  rowKey: 'id'
})

// Emits 定义
const emit = defineEmits<{
  'selection-change': [rows: RowData[]]
  'update:tableData': [data: RowData[]]
}>()

// Refs
const tableRef = ref<ExtendedTableInstance>()

// Methods
const getTableRef = () => tableRef.value
const clearSelection = () => tableRef.value?.clearSelection()
const toggleRowSelection = (row: RowData, selected?: boolean) => {
  tableRef.value?.toggleRowSelection(row, selected)
}
const toggleAllSelection = () => tableRef.value?.toggleAllSelection()
const setCurrentRow = (row: RowData) => tableRef.value?.setCurrentRow(row)

// Event handlers
const handleSelectionChange = (rows: RowData[]) => {
  emit('selection-change', rows)
}

const toggleRowExpansion = (row: RowData, expanded?: boolean) => {
  tableRef.value?.toggleRowExpansion(row, expanded)
}

const setExpandRowKeys = (rowKeys: string[]) => {
  tableRef.value?.setExpandRowKeys(rowKeys)
}

// 暴露方法
defineExpose({
  getTableRef,
  clearSelection,
  toggleRowSelection,
  toggleAllSelection,
  setCurrentRow,
  toggleRowExpansion,    // 新增
  setExpandRowKeys
})
</script>

<style scoped>
.el-table {
  width: 100%;
}
</style>