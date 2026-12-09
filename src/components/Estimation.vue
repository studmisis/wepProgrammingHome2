<script setup>
import { computed, ref } from "vue";

const num = ref();

const err = computed(() => {
	if (num.value === null || num.value === "") {
		return null;
	}

	if (num.value < 0 || num.value > 100) {
		return "Ошибка: число должно быть от 0 до 100";
	}

	return null;
});
</script>

<template>
	<input v-model.number="num" type="number" />
	<p v-if="err">{{ err }}</p>
	<div v-else>
		<p v-if="num >= 90 && num <= 100">Отлично</p>
		<p v-else-if="num >= 75 && num <= 89">Хорошо</p>
		<p v-else-if="num >= 60 && num <= 74">Удовлетворительно</p>
		<p v-else>Не сдал</p>
	</div>
</template>

<style scoped></style>
