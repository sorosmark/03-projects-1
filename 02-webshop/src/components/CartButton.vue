<script setup>
import { ref, watch } from "vue";

const props = defineProps({
    guitar: {
        type: Object,
        required: true
    }
});

const count = ref(0);

watch(count, () => {
    const minCount = 0;
    const maxCount = props.guitar.stock;
    if (count.value < minCount) {
        count.value = minCount;
    }
    else if (count.value > maxCount) {
        count.value = maxCount;
    }
});

function handleDecreaseCountClick() {
    count.value--;
}
function handleIncreaseCountClick() {
    count.value++;
}
</script>

<template>
    <div class="cart">
        <button @click="handleDecreaseCountClick()">-</button>
        <input v-model="count" type="text" name="" id=""/>
        <button @click="handleIncreaseCountClick()">+</button>
        <button @click="handleCartButtonClick()" class="add-to-cart">Add to Cart</button>
    </div>
</template>

<style scoped>
    button {
        padding: 0.25rem 1rem;
        background: var(--dark);
        color: var(--light);
    }

    input {
        width: 5ch;
        padding: 0.25rem 1rem;
        text-align: center;
    }
</style>