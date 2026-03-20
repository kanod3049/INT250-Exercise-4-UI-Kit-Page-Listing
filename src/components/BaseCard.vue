<template>
  <div class="border border-gray-200 rounded-lg p-5 bg-gray-50 shadow-sm flex flex-col justify-between h-full">
    <div>
      <div class="flex items-center justify-between mb-2 text-xs">
        <BaseBadge v-if="badgeText" :type="badgeType" :text="badgeText" />
        <p class="text-gray-400">Reusable</p>
      </div>
      <h3 class="text-md font-bold text-gray-800 my-2">{{ title }}</h3>
      <p class="text-sm text-gray-500 mb-4">{{ description }}</p>
    </div>
    <div class="mt-auto">
      <slot name="footer"></slot>
    </div>
  </div>
</template>

<script setup>
import BaseBadge from './BaseBadge.vue';

defineProps({
  title: String,
  description: String,
  badgeText: String,
  badgeType: {
    type: String,
    default: 'neutral'
  }
});
</script>