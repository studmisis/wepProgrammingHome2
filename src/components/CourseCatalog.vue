<script setup>
import { ref, computed } from "vue";

const courses = ref([
	{ id: 1, title: "Vue.js", category: "Программирование" },
	{ id: 2, title: "React", category: "Программирование" },
	{ id: 3, title: "Figma", category: "Дизайн" },
	{ id: 4, title: "UX/UI", category: "Дизайн" },
	{ id: 5, title: "Базы данных", category: "Данные" },
	{ id: 6, title: "SQL", category: "Данные" },
]);

const search = ref("");

const category = ref("Все");

const filteredCourses = computed(() => {
	return courses.value.filter((course) => {
		const searchInput = course.title
			.toLowerCase()
			.includes(search.value.toLowerCase());

		const categoryInput =
			category.value === "Все" ||
			course.category === category.value;

		return searchInput && categoryInput;
	});
});
</script>

<template>
	<h1>Каталог курсов</h1>
	<input type="text" v-model="search" placeholder="Поиск по названию" />

	<select v-model="category" style="margin-left: 15px;">
		<option value="Все">Все</option>
		<option value="Программирование">Программирование</option>
		<option value="Дизайн">Дизайн</option>
		<option value="Данные">Данные</option>
	</select>

	<ul v-if="filteredCourses.length">
		<li v-for="course in filteredCourses" :key="course.id">
			{{ course.title }} — {{ course.category }}
		</li>
	</ul>

	<p v-else>Курсы не найдены</p>
</template>

<style scoped></style>
