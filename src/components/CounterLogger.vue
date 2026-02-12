<script setup>
import { ref, watch } from "vue";

const step = ref(null);
const count = ref(0)

function gehiketa() {
    const aurrekoa = count.value;
    count.value += Number(step.value);
    console.log(`Aurrekoa: ${aurrekoa}, Berria: ${count.value}`);
}

</script>

<template>
    <input v-model="step" placeholder="Escribe un numero" />
    <p>Count: {{ count }}</p>
    <button @click="gehiketa">Gehitu</button>
</template>

<style scoped>
input {
    padding: 6px;
}
</style>
