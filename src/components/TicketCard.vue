<template>
  <div class="bg-white rounded-lg shadow-md p-6 border border-gray-200">
    <div class="flex justify-between items-start mb-3">
      <h3 class="text-xl font-semibold text-gray-800">{{ ticket.title }}</h3>
      <span
        :class="[
          'px-3 py-1 rounded-full text-sm font-medium border',
          statusColors[ticket.status],
        ]"
      >
        {{ ticket.status.replace("_", " ") }}
      </span>
    </div>
    <p v-if="ticket.description" class="text-gray-600 mb-4">
      {{ ticket.description }}
    </p>
    <p v-if="ticket.priority" class="text-sm text-gray-500 mb-4">
      Priority: {{ ticket.priority }}
    </p>
    <div class="flex gap-3">
      <button
        @click="$emit('edit', ticket)"
        class="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600 transition"
      >
        Edit
      </button>
      <button
        @click="$emit('delete', ticket.id)"
        class="px-4 py-2 bg-red-500 text-white rounded hover:bg-red-600 transition"
      >
        Delete
      </button>
    </div>
  </div>
</template>

<script setup>
defineProps({
  ticket: {
    type: Object,
    required: true,
  },
});

defineEmits(["edit", "delete"]);

const statusColors = {
  open: "bg-green-100 text-green-800 border-green-200",
  in_progress: "bg-amber-100 text-amber-800 border-amber-200",
  closed: "bg-gray-100 text-gray-800 border-gray-200",
};
</script>
