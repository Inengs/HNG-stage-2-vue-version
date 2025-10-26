<template>
  <div
    :class="[
      'fixed top-4 right-4 text-white px-6 py-3 rounded-lg shadow-lg z-50 animate-slide-in',
      bgColors[type],
    ]"
  >
    {{ message }}
  </div>
</template>

<script setup>
import { onMounted } from "vue";

const props = defineProps({
  message: {
    type: String,
    required: true,
  },
  type: {
    type: String,
    default: "info",
  },
});

const emit = defineEmits(["close"]);

const bgColors = {
  success: "bg-green-500",
  error: "bg-red-500",
  info: "bg-blue-500",
};

onMounted(() => {
  setTimeout(() => {
    emit("close");
  }, 3000);
});
</script>
