<template>
    <div :class="['p-4 rounded-md border',
        type === 'success' ? 'border-green-500 bg-green-100 text-green-800' : '',
        type === 'warning' ? 'border-yellow-500 bg-yellow-100 text-yellow-800' : '',
        type === 'error' ? 'border-red-500 bg-red-100 text-red-800' : '']">
        <h3 class="font-bold mb-1">{{ title }}</h3>
        <p class="text-sm">{{ message }}</p>
    </div>
</template>

<script setup>
defineProps({
    type: {
        type: String,
        required: true,
    },
    title: {
        type: String,
        required: true
    },
    message: {
        type: String,
        required: true
    }
});
</script>