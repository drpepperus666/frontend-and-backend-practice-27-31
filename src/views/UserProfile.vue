<template>
	<div class="user-profile">
		<div class="profile-header">
			<h1>Профиль пользователя</h1>
			<p>Управление профилем и личной информацией</p>
		</div>

		<div class="profile-content">
			<div v-if="$route.params.id" class="user-info">
				<h2>Профиль пользователя #{{ $route.params.id }}</h2>
				<p>Это страница конкретного пользователя</p>
			</div>
			<div v-else class="current-user">
				<h2>Ваш профиль</h2>
				<p>Email: user@example.com</p>
				<p>Дата регистрации: 2024-01-01</p>
			</div>

			<nav class="profile-tabs">
				<router-link to="/profile/info" class="tab">Информация</router-link>
				<router-link to="/profile/posts" class="tab">Посты</router-link>
				<router-link to="/profile/friends" class="tab">Друзья</router-link>
			</nav>

			<div class="tab-content">
				<router-view></router-view>
			</div>

			<div class="navigation-buttons">
				<button @click="goBack" class="btn">Назад</button>
				<button @click="goHome" class="btn">На главную</button>
				<button @click="goToSettings" class="btn">Настройки</button>
			</div>
		</div>
	</div>
</template>

<script>
import { useRouter } from 'vue-router'

export default {
	name: 'UserProfile',
	setup() {
		const router = useRouter()

		const goBack = () => {
			router.back()
		}

		const goHome = () => {
			router.push('/')
		}

		const goToSettings = () => {
			router.push('/settings')
		}

		return {
			goBack,
			goHome,
			goToSettings,
		}
	},
	beforeRouteEnter(to, from, next) {
		console.log('Заходим в профиль пользователя')
		next()
	},
	beforeRouteUpdate(to, from, next) {
		console.log('Обновляем параметры маршрута профиля')
		next()
	},
}
</script>

<style scoped>
.user-profile {
	width: 100%;
	background: var(--color-background);
	color: var(--color-text);
	font-family: inherit;
}

.profile-header {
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

.profile-header h1 {
	margin-bottom: 0.5rem;
	font-size: 2.25rem;
	font-weight: 700;
}

.profile-header p {
	opacity: 0.85;
	font-size: 1.125rem;
	line-height: 1.5;
}

.profile-content {
	margin: 0 20px 24px;
}

.profile-tabs {
	display: flex;
	gap: 12px;
	margin: 24px 0;
	border-bottom: 1px solid var(--color-border);
	padding-bottom: 4px;
}

.tab {
	padding: 10px 16px;
	text-decoration: none;
	color: var(--color-text);
	border-bottom: 2px solid transparent;
	font-weight: 500;
	transition: color 0.2s ease, border-color 0.2s ease;
	border-radius: 4px 4px 0 0;
}

.tab:hover {
	color: var(--color-heading);
}

.tab.router-link-active {
	border-bottom-color: var(--color-text);
	color: var(--color-heading);
	font-weight: 600;
}

.tab-content {
	padding: 20px;
	border: 1px solid var(--color-border);
	border-radius: 8px;
	min-height: 180px;
	background: var(--color-background);
}

.navigation-buttons {
	margin-top: 24px;
	display: flex;
	gap: 12px;
	flex-wrap: wrap;
}

.btn {
	padding: 10px 20px;
	background: var(--color-background);
	color: var(--color-text);
	border: 1px solid var(--color-border);
	border-radius: 6px;
	cursor: pointer;
	font-weight: 500;
	transition: background 0.2s ease, color 0.2s ease;
}

.btn:hover {
	background: var(--color-background-soft);
	color: var(--color-heading);
}

.profile-header {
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
.profile-header::before {
	content: '';
	position: absolute;
	top: 0;
	left: 0;
	width: 100%;
	height: 100%;
	background-image: url('../../public/image/11.gif'); /* ← твой GIF из public/ */
	background-size: cover;
	background-position: center;
	background-repeat: no-repeat;
	z-index: 0;
}

/* Затемнение для читаемости */
.profile-header::after {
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
.profile-header h1,
.profile-header p {
	position: relative;
	z-index: 2;
	margin: 0;
}

.profile-header h1 {
	font-size: 2.5rem;
	font-weight: 700;
	line-height: 1.2;
	margin-bottom: 12px;
	text-shadow: 0 2px 4px rgba(0, 0, 0, 1.0);
	color: white;
}

.profile-header p {
	font-size: 1.25rem;
	opacity: 0.95;
	line-height: 1.5;
	text-shadow: 0 1px 2px rgba(0, 0, 0, 0.6);
	color: rgb(230, 230, 230);
}
</style>