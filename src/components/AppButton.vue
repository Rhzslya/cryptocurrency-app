<template>
  <button
    class="bg-blue-500 text-white rounded-md font-semibold px-3 py-2"
    @click="emit('click')"
  >
    {{ label }}
  </button>
</template>

<script setup lang="ts">
const emit = defineEmits(["click"]);

defineProps<{ label: string }>();
</script>
