<script setup>
defineProps({
    rating: {
        type: Number,
        required: true
    }
})
const stars = '★';
</script>

<template>
    <div>
        <p>Rating: {{ stars.repeat(rating) }} ({{ rating }})</p>
    </div>
</template>