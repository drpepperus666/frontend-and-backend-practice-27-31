<template>
	<div class="user-settings">
		<div class="settings-header">
			<h1>Настройки</h1>
			<p>Управление параметрами приложения</p>
		</div>

		<div class="settings-container">
			<div class="settings-tabs">
				<router-link to="/settings/general" class="tab">Основные</router-link>
				<router-link to="/settings/security" class="tab"
					>Безопасность</router-link
				>
				<router-link to="/settings/notifications" class="tab"
					>Уведомления</router-link
				>
			</div>
			<div class="settings-content">
				<p>Активная вкладка: {{ currentTab }}</p>
				<router-view :current-tab="currentTab"></router-view>
			</div>
		</div>
	</div>
</template>

<script>
export default {
	name: 'UserSettings',
	props: {
		tab: {
			type: String,
			default: 'general',
		},
	},
	computed: {
		currentTab() {
			return this.tab || 'general'
		},
	},
}
</script>

<style scoped>

.user-settings {
	width: 100%;
	background: var(--color-background);
	color: var(--color-text);
	font-family: inherit;
}

.settings-header {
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

.settings-header h1 {
	margin-bottom: 0.5rem;
	font-size: 2.25rem; /* 36px */
	font-weight: 700;
	line-height: 1.2;
}

.settings-header p {
	opacity: 0.85;
	font-size: 1.125rem; /* 18px */
	line-height: 1.5;
}

.settings-container {
	margin: 0 20px 24px;
}

.settings-tabs {
	display: flex;
	gap: 12px;
	margin: 24px 0;
	flex-wrap: wrap;
	border-bottom: 1px solid var(--color-border);
	padding-bottom: 4px;
}

.tab {
	padding: 10px 20px;
	text-decoration: none;
	color: var(--color-text);
	border: 1px solid var(--color-border);
	border-radius: 6px 6px 0 0;
	font-weight: 500;
	transition: all 0.2s ease;
	background: var(--color-background);
}

.tab:hover {
	color: var(--color-heading);
	border-color: var(--color-border-hover);
	background: var(--color-background-soft);
}

.tab.router-link-active {
	background: var(--color-background);
	color: var(--color-heading);
	font-weight: 600;
	border-bottom-color: var(--color-text);
}

.settings-content {
	padding: 24px;
	border: 1px solid var(--color-border);
	border-radius: 10px;
	background: var(--color-background);
	min-height: 180px;
}

.settings-header {
	border-bottom: 1px solid var(--color-border);
}
.settings-header {
	position: relative;
	width: 100%;
	padding: 48px 24px;
	min-height: 160px;
	text-align: center;
	margin-bottom: 2.5rem;
	display: flex;
	flex-direction: column;
	justify-content: center;
	align-items: center;
	overflow: hidden;
	color: white; /* белый текст */
}

/* GIF как фон */
.settings-header::before {
	content: '';
	position: absolute;
	top: 0;
	left: 0;
	width: 100%;
	height: 100%;
	background-image: url('../../public/image/3.gif'); /* ← твой путь к GIF */
	background-size: cover;
	background-position: center;
	background-repeat: no-repeat;
	z-index: 0;
}

/* Затемнение для читаемости текста */
.settings-header::after {
	content: '';
	position: absolute;
	top: 0;
	left: 0;
	width: 100%;
	height: 100%;
	background: rgba(0, 0, 0, 0.5); /* затемнение — регулируй по вкусу */
	z-index: 1;
}

/* Текст поверх всего */
.settings-header h1,
.settings-header p {
	position: relative;
	z-index: 2;
}

.settings-header h1 {
	margin-bottom: 0.5rem;
	font-size: 2.25rem;
	font-weight: 700;
	line-height: 1.2;
	text-shadow: 0 2px 4px rgba(0, 0, 0, 0.5);
}

.settings-header p {
	opacity: 0.9;
	font-size: 1.125rem;
	line-height: 1.5;
	text-shadow: 0 1px 2px rgba(0, 0, 0, 0.5);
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
	background-image: url('/image/4.gif'); /* путь из public/ */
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
</style>