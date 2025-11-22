<template>
  <div class="flex flex-col items-center p-8">
    <h1 class="text-3xl font-bold text-primary mb-4">
      Hello Vue + Tailwind (CDN)!
    </h1>
    <button
      @click="count++"
      class="px-4 py-2 rounded-lg bg-primary text-white"
    >
      Clicked: {{ count }}x
    </button>
  </div>
</template>

<script setup>
import { ref } from "vue"
const count = ref(0)
</script>
