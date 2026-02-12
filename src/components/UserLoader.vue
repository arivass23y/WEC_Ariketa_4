<script setup>
import { ref, watch } from "vue";

const userId = ref(null);
const mezua = ref("")

watch(userId, (newId) => {
    mezua.value = `${newId} erabiltzailearen datuak kargatzen`;

    setTimeout(() => {
        mezua.value = `${newId} erabiltzailearen datuak kargatuta`;
    }, 3000);
});

</script>

<template>
    <input v-model="userId" placeholder="Escribe una id de usuario" />
    <p>{{ mezua }}</p>
</template>

<style scoped>
input {
    padding: 6px;
}
</style>
