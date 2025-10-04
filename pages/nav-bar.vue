<script setup lang="ts">
import { defineProps } from "vue";

const navbarStyle = {
  transparent: "bg-transparent text-white",
  light: "bg-white text-black",
};

const props = defineProps<{
  variant?: "transparent" | "light";
}>();
</script>

<template>
  <div :class="[
    navbarStyle[props.variant || 'transparent'],
    'transition-all duration-150 h-24 w-full text-center text-5xl flex justify-center items-center font-bold font-serif',
  ]">
    <span class="ml-2">BabyBoom</span>
  </div>
</template>
