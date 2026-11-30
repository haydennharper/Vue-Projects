<script setup>
import { ref } from "vue";
const year = ref(2026);
</script>

<template>
	<footer>Created by <span>Professor Pickle</span> &copy; {{ year }}</footer>
</template>

<style scoped>
footer {
	position: fixed;
	margin: 0 auto;
	bottom: 0;
	text-align: center;
	color: #ccd6d9;
	padding-bottom: 20px;
}

span {
	font-family: cursive;
}
</style>
