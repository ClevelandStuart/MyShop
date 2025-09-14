<script setup lang="ts">
import { ElInput } from 'element-plus' 
// import h from vue if you need to use it
import {type ComponentInstance, getCurrentInstance, h } from 'vue'

// const props = defineProps<Partial<InputProps>>()

const vm = getCurrentInstance();

function changeRef(exposed: any) {
    if (vm) {
        vm.exposed = exposed;
    }
}

defineExpose({} as ComponentInstance<typeof ElInput>)
</script>
<template>
    <div>
        <div>二次封装 Input 的自定义内容</div>
        <!-- <el-input v-bind="{...$attrs, ...props}"></el-input> -->
        <component :is="h(ElInput, {...$attrs, ref: changeRef}, $slots)"></component>
    </div>
</template>