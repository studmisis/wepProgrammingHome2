<script setup>
import { computed, ref } from "vue";

const lists = ref([]);
const data = ref("");

const count = computed(() => lists.value.length);
const isEmpty = computed(() => count.value === 0);

function addItem() {
	if (!data.value.trim()) return;
	lists.value.push(data.value);
	data.value = "";
}

function removeItem(id) {
	lists.value = lists.value.filter((el, i) => i !== id);
}
</script>

<template>
	<input type="text" v-model="data" />
	<button @click="addItem">Добавить</button>
	<p v-if="isEmpty">Список пуст</p>
	<p v-else>Количество элементов: {{ count }}</p>
	<ul>
		<li
			v-for="(value, index) in lists"
			:key="index"
			style="margin-bottom: 15px"
		>
			<span>{{ value }}</span>
			<button @click="removeItem(index)" style="margin-left: 15px">
				Удалить
			</button>
		</li>
	</ul>
</template>

<style scoped></style>
