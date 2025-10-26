<template>
  <div class="min-h-screen flex flex-col">
    <main class="grow">
      <slot></slot>
    </main>
    <footer class="bg-gray-800 text-white py-6 mt-auto">
      <div class="max-w-container mx-auto px-4 text-center">
        <p>&copy; 2025 TicketFlow. All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>

<script setup></script>
