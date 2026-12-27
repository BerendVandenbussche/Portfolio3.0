<script setup>
import { useI18n } from "vue-i18n";

const { t } = useI18n();

defineProps({
  title: String,
});
</script>

<template>
  <li class="px-4">
    <router-link :to="`#${title}`">{{ t(`navigation.${title}`) }}</router-link>
  </li>
</template>

<style scoped></style>
