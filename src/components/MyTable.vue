<template>
  <el-table v-bind="$attrs" :data="tableData">
    <el-table-column v-for="col in columns" :key="col.prop" v-bind="col">
      <template #default="scope" v-if="$slots[col.prop]">
        <slot :name="col.prop" v-bind="scope"></slot>
      </template>
    </el-table-column>
  </el-table>
</template>

<script setup lang="ts">
import { ElTable } from 'element-plus';

interface RowData {
  [key: string]: any;
}

interface Column {
  prop: string;
  label: string;
  width?: number;
  sortable?: boolean;
  align?: 'left' | 'center' | 'right';
  headerAlign?: 'left' | 'center' | 'right';
  fixed?: boolean | 'left' | 'right';
  [key: string]: any;
}

defineProps<{
  tableData: RowData[];
  columns: Column[];
}>()
</script>

<style scoped lang="scss"></style>