<script setup>
import { useI18n } from "vue-i18n";

const { t } = useI18n();

defineProps({
  navigationItem: String,
});
</script>

<template>
  <router-link :to="`#${navigationItem}`" class="py-2 px-4">
    {{ t(`navigation.${navigationItem}`) }}
  </router-link>
</template>

<style scoped></style>
