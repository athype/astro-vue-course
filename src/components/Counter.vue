<script setup>
import { ref } from 'vue';
const props = defineProps({
  initialCount: Number
});
const count = ref(props.initialCount ?? 0);
</script>
<template>
  <div>
    <slot name="top"></slot>
    <button @click="count++">{{ count }}</button>
    <slot name="bottom"></slot>
  </div>
</template>