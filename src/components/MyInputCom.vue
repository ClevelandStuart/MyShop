<script setup lang="ts">
import { ElInput, type InputInstance, type InputProps } from 'element-plus'
import { defineProps, defineEmits, useAttrs, useSlots, ref, defineExpose } from 'vue'

// 1. 透传属性类型
const props = defineProps<InputProps>()
const emits = defineEmits(['input', 'change', 'blur', 'focus', 'clear', 'update:modelValue'])

const attrs = useAttrs()
const slots = useSlots()

// 2. ref 透传方法
const inputRef = ref<InputInstance>()

defineExpose({
  focus: () => inputRef.value?.focus(),
  blur: () => inputRef.value?.blur(),
  clear: () => inputRef.value?.clear(),
  inputRef,
})
</script>

<template>
  <div>
    <div>二次封装 Input 的自定义内容</div>
    <!-- 3. 属性、事件、插槽、ref 全部透传 -->
    <ElInput
      v-bind="{ ...props, ...attrs }"
      ref="inputRef"
    >
      <template v-for="(_, name) in slots" #[name]="slotProps">
        <slot :name="name" v-bind="slotProps" />
      </template>
    </ElInput>
  </div>
</template>