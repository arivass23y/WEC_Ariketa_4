<script setup>
import { computed, ref, watch } from "vue";

const age = ref(null);

const mota = computed(() => {
    if (age.value < 18) {
        return "Adingabekoa";
    } else if (18 < age.value && age.value < 65) {
        return "Heldua";
    } else {
        return "Nagusia";
    }
});

watch(age, (newAge, oldAge) => {
    console.log(`La edad ha cambiado de ${oldAge} a ${newAge}`);
});

</script>

<template>
    <input v-model="age" placeholder="Escribe tu edad" />
    <p>Edad: {{ age }}</p>
    <p>Mota: {{ mota }}</p>
</template>

<style scoped>
input {
    padding: 6px;
}
</style>
