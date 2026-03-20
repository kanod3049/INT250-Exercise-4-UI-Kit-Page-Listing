<template>
    <button
    :class="[
        'px-5 py-3 rounded-xl font-medium text-sm transition-colors duration-200',
        !disabled && variant === 'primary' ? 'bg-blue-600 border-blue-600 text-white hover:bg-blue-700 hover:border-blue-700' : '',
        !disabled && variant === 'secondary' ? 'bg-gray-600 border-gray-600 text-white hover:bg-gray-900 hover:border-gray-900' : '',
        !disabled && variant === 'outline' ? 'border border-blue-600 text-blue-600 hover:bg-blue-100' : '',
        
        disabled ? 'bg-gray-300 border-gray-300 text-gray-500 cursor-not-allowed' : ''
    ]" 
    :disabled="disabled">
    <slot></slot>
    </button>
</template>

<script setup>
 defineProps({
    variant: {
        type: String,
        default: 'primary'
    },
    disabled: {
        type: Boolean,
        default: false
    }
});
</script>