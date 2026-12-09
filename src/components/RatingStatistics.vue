<script setup>
import { ref, computed } from "vue";

const students = ref([
	{ id: 1, name: "Дмитрий", rating: 85 },
	{ id: 2, name: "Алексей", rating: 55 },
	{ id: 3, name: "Иван", rating: 70 },
	{ id: 4, name: "Мария", rating: 95 },
]);

const maxRating = computed(() => {
	if (students.value.length === 0) return "-";
	return Math.max(...students.value.map((student) => student.rating));
});

const minRating = computed(() => {
	if (students.value.length === 0) return "-";
	return Math.min(...students.value.map((student) => student.rating));
});

const averageScore = computed(() => {
	if (students.value.length === 0) return 0;

	const sum = students.value.reduce((acc, student) => acc + student.rating, 0);
	return (sum / students.value.length);
});

const passedCount = computed(() => {
	return students.value.filter((student) => student.rating >= 60).length;
});

function addRating(student) {
	student.rating += 5;
}

function removeRating(student) {
	student.rating -= 5;
}
</script>

<template>
	<h2>Статистика оценок</h2>

	<p>Максимальная оценка: {{ maxRating }}</p>
	<p>Минимальная оценка: {{ minRating }}</p>
	<p>Средняя оценка: {{ averageScore }}</p>
	<p>Количество сдавших: {{ passedCount }}</p>

	<h2>Студенты</h2>

	<ul>
		<li v-for="student in students" :key="student.id" style="margin-bottom: 15px;">
			{{ student.name }} — {{ student.rating }}

			<button @click="addRating(student)" style="margin: 0 15px;">+5</button>
			<button @click="removeRating(student)">-5</button>
		</li>
	</ul>
</template>

<style scoped></style>
