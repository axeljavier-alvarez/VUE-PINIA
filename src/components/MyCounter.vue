<script setup>
import { useCounterStore } from '@/stores/Counter'
const counterStore = useCounterStore()
</script>

<template>
    <button @click="counterStore.decrement">
        -
    </button>
    <span>
        {{ counterStore.count }}
    </span>
    <button @click="counterStore.increment">
        +
    </button>
</template>