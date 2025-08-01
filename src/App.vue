<script setup>
import { ref } from "vue";

const count = ref(0);

const increase = () => {
  count.value++;
};

const decrease = () => {
  if (count.value > 0) {
    count.value--;
  }
};
</script>

<template>
  <main class="flex flex-col items-center justify-center h-screen">
    <div class="bg-blue-100 shadow-md rounded-lg p-8 text-center">
      <h1 class="text-2xl font-semibold">Counter</h1>
      <span class="text-7xl" id="value">{{ count }}</span>
      <div class="flex space-x-4 mt-4 items-center justify-center">
        <button
          class="bg-blue-500 hover:bg-blue-700 py-2 px-6 text-dark font-bold rounded"
          type="button"
          id="decrease"
          @click="decrease"
        >
          -
        </button>
        <button
          class="bg-blue-500 hover:bg-blue-700 py-2 px-4 text-dark font-bold rounded"
          type="button"
          id="increase"
          @click="increase"
        >
          +
        </button>
      </div>
    </div>
  </main>
</template>

<style scoped></style>
