<script setup>
import GuitarImage from './GuitarImage.vue';
import GuitarStock from './GuitarStock.vue';
import GuitarRating from './GuitarRating.vue';
import CartButton from './CartButton.vue';
defineProps({
    guitar: {
        type: Object,
        required: true
    }
})

</script>

<template>
    <div>
        <div class="left-column">
            <GuitarImage :title="guitar.title"/>
        </div>
        <div class="right-column">
            <h2>{{ guitar.title }}</h2>
            <p>{{ guitar.description }}</p>
            <GuitarStock :stock="guitar.stock"/>
            <GuitarRating :rating="guitar.rating"/>
            <CartButton v-if="guitar.stock > 0" :guitar="guitar"/>
        </div>
    </div>
</template>


<style scoped>
</style>