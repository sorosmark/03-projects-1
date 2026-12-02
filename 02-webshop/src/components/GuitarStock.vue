<script setup>
defineProps({
    stock: {
        type: Object,
        required: true
    }
})
</script>

<template>
    <div>
        <p v-if="stock > 3" style="color: green;" >In stock</p>
        <p v-else-if="stock < 3 && stock > 0" style="color: yellow;" >Last chance, only {{ stock }} left</p>
        <p v-else style="color: red;" >Out of stock</p>
    </div>
</template>
