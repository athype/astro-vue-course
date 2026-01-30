<script setup>
import { useMouse } from '@vueuse/core';
import { computed, ref, watch } from 'vue';
const { x, y } = useMouse();

const el = ref();

const cssRotate = computed(() => {
    if (!el.value) return 'rotate(0deg)';
    const rect = el.value.getBoundingClientRect();
    const centerX = rect.left + rect.width / 2;
    const centerY = rect.top + rect.height / 2;

    const deltaX = x.value - centerX;
    const deltaY = y.value - centerY;

    const angle = Math.atan2(deltaY, deltaX) * (180 / Math.PI) + 90;
    return `rotate(${angle}deg)`;
});

</script>

<template>
    <span id="rotateMe" ref="el">🧑‍🚀</span>
</template>
<style scoped>
#rotateMe {
    display: inline-block;
    transform-origin: center center;
    transform: v-bind(cssRotate);
}
</style>