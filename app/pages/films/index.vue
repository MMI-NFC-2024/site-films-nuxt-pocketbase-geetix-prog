<script setup lang="ts">
    const nuxtApp = useNuxtApp();
    const films = await nuxtApp.$pb.collection("films").getFullList();
</script>

<template>
    <h1 class="text-red-500">Films</h1>
    <ul>
        <li v-for="film in films">{{  film.titre }}</li>
    </ul>
</template>