<template>
	<div class="palette-view">
		<div class="palette-header">
			<h1>Генератор цветовых палитр</h1>
			<p>
				Создавайте, редактируйте и экспортируйте гармоничные цветовые палитры
			</p>
			
		</div>
		<PaletteGenerator />
	</div>
</template>

<script>
import PaletteGenerator from '../components/PaletteGenerator.vue'

export default {
	name: 'PaletteView',
	components: {
		PaletteGenerator,
	},
}
</script>

<style scoped>
.palette-view {
	width: 100%;
	background: var(--color-background);
	color: var(--color-text);
}

.palette-header {
	background: var(--color-background-soft);
	color: var(--color-heading);
	padding: 48px 24px;
	min-height: 160px;
	text-align: center;
	margin-bottom: 2.5rem;
	display: flex;
	flex-direction: column;
	justify-content: center;
	align-items: center;
	border-bottom: 1px solid var(--color-border);
}

.palette-header h1 {
	margin-bottom: 0.5rem;
	font-size: 2.25rem; /* 36px */
	font-weight: 700;
	line-height: 1.2;
}

.palette-header p {
	opacity: 0.85;
	font-size: 1.125rem; /* 18px */
	line-height: 1.5;
}

.palette-view {
	width: 100%;
	background: var(--color-background);
}

.palette-header {
	position: relative;
	width: 100%;
	height: 300px; /* или min-height, если хочешь гибкости */
	overflow: hidden;
	display: flex;
	align-items: center;
	justify-content: center;
	margin-bottom: 2rem;
}

/* Фон — GIF */
.palette-header::before {
	content: '';
	position: absolute;
	top: 0;
	left: 0;
	width: 100%;
	height: 100%;
	background-image: url('../../public/image/1.gif'); /* ← твой путь к GIF */
	background-size: cover;
	background-position: center;
	background-repeat: no-repeat;
	z-index: 0;
}

/* Затемнение, чтобы текст был читаем */
.palette-header::after {
	content: '';
	position: absolute;
	top: 0;
	left: 0;
	width: 100%;
	height: 100%;
	background: rgba(255, 255, 255, 0); /* ← затемнение — можешь менять 0.5 */
	z-index: 1;
}

/* Текст поверх всего */
.palette-header h1,
.palette-header p {
	position: relative;
	z-index: 2;
}

.palette-header h1 {
	color: white;
	margin: 0 0 12px;
	font-size: 2.5rem;
	font-weight: 700;
	line-height: 1.2;
	text-shadow: 0 2px 4px rgba(0, 0, 0, 1.0);
}

.palette-header p {
	color: rgb(230, 230, 230);
	margin: 0;
	font-size: 1.25rem;
	opacity: 0.95;
	text-shadow: 0 1px 2px rgba(0, 0, 0, 0.6);
}

.settings-header {
	position: relative;
	width: 100%;
	height: 300px; /* как в PaletteView */
	overflow: hidden;
	display: flex;
	flex-direction: column;
	justify-content: center;
	align-items: center;
	margin-bottom: 2rem;
	color: white;
	text-align: center;
}

/* GIF-фон */
.settings-header::before {
	content: '';
	position: absolute;
	top: 0;
	left: 0;
	width: 100%;
	height: 100%;
	background-image: url('../../public/image/2.gif'); /* путь из public/ */
	background-size: cover;
	background-position: center;
	background-repeat: no-repeat;
	z-index: 0;
}

/* Затемнение */
.settings-header::after {
	content: '';
	position: absolute;
	top: 0;
	left: 0;
	width: 100%;
	height: 100%;
	background: rgba(0, 0, 0, 0.5);
	z-index: 1;
}

/* Текст поверх */
.settings-header h1,
.settings-header p {
	position: relative;
	z-index: 2;
	margin: 0;
}

.settings-header h1 {
	font-size: 2.5rem; /* 40px */
	font-weight: 700;
	line-height: 1.2;
	margin-bottom: 12px;
	text-shadow: 0 2px 4px rgba(0, 0, 0, 1.0);
	color: white;
}

.settings-header p {
	font-size: 1.25rem; /* 20px */
	opacity: 0.95;
	line-height: 1.5;
	text-shadow: 0 1px 2px rgba(0, 0, 0, 0.6);
	color: rgb(230, 230, 230);
}
/* Адаптивность */
@media (max-width: 768px) {
	.palette-header {
		height: 240px;
	}
	.header-content h1 {
		font-size: 2rem;
	}
	.header-content p {
		font-size: 1.1rem;
	}
}

@media (max-width: 480px) {
	.palette-header {
		height: 200px;
	}
	.header-content h1 {
		font-size: 1.75rem;
	}
	.header-content p {
		font-size: 1rem;
	}
}
</style>