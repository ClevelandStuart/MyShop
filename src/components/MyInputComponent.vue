<script setup lang="ts">
import { ElInput, type InputInstance, type InputProps } from 'element-plus'
import { defineProps, useAttrs, useSlots, ref, defineExpose, getCurrentInstance, type ComponentInstance } from 'vue'

const props = defineProps<InputProps>()
const attrs = useAttrs()
const slots = useSlots()

const inputRef = ref<InputInstance>()

const vm = getCurrentInstance();

function changeRef(exposed: any) {
    if (vm) {
        vm.exposed = exposed;
    }
}

defineExpose({} as ComponentInstance<typeof ElInput>)

defineExpose({
  focus: () => inputRef.value?.focus(),
  blur: () => inputRef.value?.blur(),
  clear: () => inputRef.value?.clear(),
  inputRef,
})
</script>

<template>
  <div class="my-input">
    <div>二次封装 Input 的自定义内容</div>
    <ElInput
      v-bind="{ ...props, ...attrs }"
      ref="changeRef"
    >
      <template v-for="name in Object.keys(slots)" #[name]="slotProps">
        <slot :name="name" v-bind="slotProps || {}" />
      </template>
    </ElInput>
  </div>
</template>