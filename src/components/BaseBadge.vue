<template>
    <span
    :class="[
        'inline-flex items-center rounded-full text-xs font-bold',
        type === 'success' ? 'px-4 py-2 bg-green-100 text-green-800' : '',
        type === 'warning' ? 'px-4 py-2 bg-yellow-100 text-yellow-800' : '',
        type === 'error' ? 'px-4 py-2 bg-red-100 text-red-800' : '',
        type === 'neutral' ? 'px-4 py-2 bg-gray-100 text-gray-700' : '',
        type === 'blue' ? 'px-2.5 py-1 bg-blue-100 text-blue-600' : '',
    ]">
    {{ text }}
    </span>
</template>

<script setup>
 defineProps({
    type: {
        type: String,
        default: 'neutral'
    },
    text: {
        type: String,
        required: true
    }
});
</script>