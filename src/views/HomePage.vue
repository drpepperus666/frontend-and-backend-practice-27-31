<template>
	<div class="home-page">
		<div class="welcome-section">
			<h1>Vue 3 Практика - Основы</h1>
			<p>Изучаем реактивность, директивы, компоненты и Vue Router</p>
		</div>

		<nav class="examples-navigation">
			<button
				@click="currentDemo = 'reactive'"
				:class="{ active: currentDemo === 'reactive' }"
				class="nav-button"
			>
				Пример 1: Реактивность
			</button>
			<button
				@click="currentDemo = 'conditional'"
				:class="{ active: currentDemo === 'conditional' }"
				class="nav-button"
			>
				Пример 2: Списки и условия
			</button>
			<button
				@click="currentDemo = 'events'"
				:class="{ active: currentDemo === 'events' }"
				class="nav-button"
			>
				Пример 3: События
			</button>
			<button
				@click="currentDemo = 'usercards'"
				:class="{ active: currentDemo === 'usercards' }"
				class="nav-button"
			>
				Пример 4: Компоненты и пропсы
			</button>
		</nav>

		<main class="demo-content">
			<ReactiveDemo v-if="currentDemo === 'reactive'" />
			<ConditionalListDemo v-else-if="currentDemo === 'conditional'" />
			<EventComputedDemo v-else-if="currentDemo === 'events'" />
			<UserCards v-else-if="currentDemo === 'usercards'" />
			<div v-else class="welcome-message">
				<h2>Добро пожаловать!</h2>
				<p>Выберите пример для изучения из навигации выше.</p>
			</div>
		</main>
	</div>
</template>

<script>
import ReactiveDemo from '../components/ReactiveDemo.vue'
import ConditionalListDemo from '../components/ConditionalListDemo.vue'
import EventComputedDemo from '../components/EventComputedDemo.vue'
import UserCards from '../components/UserCards.vue'
import { ref } from 'vue'

export default {
	name: 'HomePage',
	components: {
		ReactiveDemo,
		ConditionalListDemo,
		EventComputedDemo,
		UserCards,
	},
	setup() {
		const currentDemo = ref('reactive')

		return {
			currentDemo,
		}
	},
}
</script>

<style scoped>
.home-page {
	width: 100%;
	background: var(--color-background);
	color: var(--color-text);
	font-family: inherit;
}

.welcome-section {
	text-align: center;
	padding: 48px 24px;
	min-height: 160px;
	background: var(--color-background-soft);
	color: var(--color-heading);
	margin-bottom: 2.5rem;
	display: flex;
	flex-direction: column;
	justify-content: center;
	align-items: center;
	border-bottom: 1px solid var(--color-border);
}

.welcome-section h1 {
	margin-bottom: 0.5rem;
	font-size: 2.25rem; /* 36px */
	font-weight: 700;
	line-height: 1.2;
}

.welcome-section p {
	opacity: 0.85;
	font-size: 1.125rem; /* 18px */
	line-height: 1.5;
}

.examples-navigation {
	display: flex;
	justify-content: center;
	gap: 0.75rem;
	padding: 1rem;
	background-color: var(--color-background);
	border: 1px solid var(--color-border);
	border-radius: 50px;
	flex-wrap: wrap;
	margin: 0 20px 2rem;
	box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
}

.nav-button {
	padding: 0.65rem 1.25rem;
	border: 1px solid var(--color-border);
	background-color: transparent;
	color: var(--color-text);
	border-radius: 50px;
	cursor: pointer;
	font-size: 1rem;
	font-weight: 500;
	transition: all 0.2s ease;
	white-space: nowrap;
	min-width: 140px;
	text-align: center;
}

.nav-button:hover {
	background-color: var(--color-background-soft);
	border-color: var(--color-border-hover);
	color: var(--color-heading);
	transform: translateY(-1px);
}

.nav-button.active {
	background-color: var(--color-text);
	color: var(--color-background);
	border-color: var(--color-text);
	font-weight: 600;
	box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1);
}

.demo-content {
	background-color: var(--color-background);
	border: 1px solid var(--color-border);
	border-radius: 12px;
	padding: 1.75rem;
	margin: 0 20px 24px;
	box-shadow: 0 2px 10px rgba(0, 0, 0, 0.03);
}

.welcome-message {
	text-align: center;
	padding: 4rem 2rem;
	color: var(--color-text);
	opacity: 0.8;
}

.welcome-message h2 {
	margin-bottom: 1rem;
	color: var(--color-heading);
	font-size: 1.75rem;
	font-weight: 600;
}

.welcome-section {
	position: relative;
	width: 100%;
	height: 300px;
	overflow: hidden;
	text-align: center;
	margin-bottom: 2.5rem;
	display: flex;
	flex-direction: column;
	justify-content: center;
	align-items: center;
	color: white;
}

/* GIF как фон */
.welcome-section::before {
	content: '';
	position: absolute;
	top: 0;
	left: 0;
	width: 100%;
	height: 100%;
	background-image: url('../../public/image/black-banner-anime.gif'); /* ← твой GIF из public/ */
	background-size: cover;
	background-position: center;
	background-repeat: no-repeat;
	z-index: 0;
}

/* Затемнение */
.welcome-section::after {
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
.welcome-section h1,
.welcome-section p {
	position: relative;
	z-index: 2;
	margin: 0;
}

.welcome-section h1 {
	font-size: 2.5rem;
	font-weight: 700;
	line-height: 1.2;
	margin-bottom: 12px;
	text-shadow: 0 2px 4px rgba(0, 0, 0, 1.0);
	color: white;
}

.welcome-section p {
	font-size: 1.25rem;
	opacity: 0.95;
	line-height: 1.5;
	text-shadow: 0 1px 2px rgba(0, 0, 0, 0.6);
	color: rgb(230, 230, 230);
}
</style>