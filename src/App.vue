<!-- App.vue -->
<template>
	<div id="app">
		<!-- Заголовок с GIF-фоном и белым текстом -->
		<header class="app-header">
			<h1>Генератор цветовых палитр</h1>
			<p>Создавайте, редактируйте и экспортируйте гармоничные цветовые палитры</p>
		</header>

		<!-- Основной контент — генератор палитр -->
		<main class="main-content">
			<PaletteGenerator />
		</main>

	</div>
</template>

<script setup>
import PaletteGenerator from '@/components/PaletteGenerator.vue'
</script>

<style>
* {
	margin: 0;
	padding: 0;
	box-sizing: border-box;
}

html,
body {
	width: 100%;
	margin: 0;
	padding: 0;
	background: var(--color-background);
	color: var(--color-text);
	font-family: Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen,
		Ubuntu, Cantarell, 'Fira Sans', 'Droid Sans', 'Helvetica Neue', sans-serif;
	line-height: 1.6;
	-webkit-font-smoothing: antialiased;
	-moz-osx-font-smoothing: grayscale;
}

#app {
	min-height: 100vh;
	display: flex;
	flex-direction: column;
	width: 100%;
}

/* Заголовок с GIF-фоном */
.app-header {
	position: relative;
	width: 100%;
	height: 300px; /* высота как у вас в .profile-header */
	overflow: hidden;
	display: flex;
	flex-direction: column;
	justify-content: center;
	align-items: center;
	color: white;
	text-align: center;
}

/* GIF-фон */
.app-header::before {
	content: '';
	position: absolute;
	top: 0;
	left: 0;
	width: 100%;
	height: 100%;
	background-image: url('../../public/image/16.gif'); /* ← ваш GIF из public/ */
	background-size: cover;
	background-position: center;
	background-repeat: no-repeat;
	z-index: 0;
}

/* Затемнение для читаемости текста */
.app-header::after {
	content: '';
	position: absolute;
	top: 0;
	left: 0;
	width: 100%;
	height: 100%;
	background: rgba(0, 0, 0, 0.5); /* затемнение 50% */
	z-index: 1;
}

/* Текст поверх фона */
.app-header h1,
.app-header p {
	position: relative;
	z-index: 2;
	margin: 0;
	padding: 0 24px;
	text-shadow: 0 2px 4px rgba(0, 0, 0, 0.8);
}

.app-header h1 {
	font-size: 2.5rem; /* 40px */
	font-weight: 700;
	line-height: 1.2;
	margin-bottom: 12px;
	color: white;
}

.app-header p {
	font-size: 1.25rem; /* 20px */
	opacity: 0.95;
	line-height: 1.5;
	color: rgb(230, 230, 230);
}

/* Основной контент — генератор палитр */
.main-content {
	flex: 1;
	width: 100%;
	padding: 2rem;
	background: var(--color-background);
	color: var(--color-text);
}

/* Футер */
.app-footer {
	background: var(--color-background-soft);
	color: var(--color-text);
	text-align: center;
	padding: 1rem;
	margin-top: auto;
	width: 100%;
	border-top: 1px solid var(--color-border);
	font-size: 0.9rem;
	opacity: 0.85;
}

/* Адаптивность */
@media (max-width: 768px) {
	.app-header {
		height: 240px;
	}
	.app-header h1 {
		font-size: 2rem;
	}
	.app-header p {
		font-size: 1.1rem;
	}
}

@media (max-width: 480px) {
	.app-header {
		height: 200px;
	}
	.app-header h1 {
		font-size: 1.75rem;
	}
	.app-header p {
		font-size: 1rem;
	}
}
</style>