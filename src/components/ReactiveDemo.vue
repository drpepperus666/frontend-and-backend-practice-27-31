<template>
	<div class="demo-container">
		<h2>Пример 1: Реактивность и v-model</h2>
		<p>
			Директива v-model создает двустороннее связывание между элементом формы и
			данными компонента.
		</p>
		
		<div class="input-group">
			<label>Введите ваше имя:</label>
			<input
				v-model="userName"
				placeholder="Например: Иван"
				class="text-input"
			/>
		</div>
		
		<p>
			Привет, <strong>{{ userName }}</strong
			>!
		</p>
		
		<div class="input-group">
			<label>Опишите ваши интересы:</label>
			<textarea
				v-model="userBio"
				placeholder="Расскажите о себе..."
				class="text-area"
				rows="3"
			></textarea>
			<p>Длина текста: {{ userBio.length }} символов</p>
		</div>
		
		<div class="input-group">
			<label>Выберите технологию:</label>
			<select v-model="selectedTech" class="select-input">
				<option value="vue">Vue.js</option>
				<option value="react">React</option>
				<option value="angular">Angular</option>
			</select>
			<p>Вы выбрали: {{ getTechName(selectedTech) }}</p>
		</div>
		
		<div class="input-group">
			<label>
				<input type="checkbox" v-model="isSubscribed" />
				Получать уведомления
			</label>
			<p v-if="isSubscribed">Вы подписаны на уведомления</p>
			<p v-else>Вы не подписаны на уведомления</p>
		</div>
		
		<div class="input-group">
			<label>Уровень опыта:</label>
			<div>
				<label>
					<input type="radio" v-model="experienceLevel" value="beginner" />
					Начинающий
				</label>
				<label>
					<input type="radio" v-model="experienceLevel" value="intermediate" />
					Средний
				</label>
				<label>
					<input type="radio" v-model="experienceLevel" value="advanced" />
					Продвинутый
				</label>
			</div>
		</div>
		<p>Ваш уровень: {{ getExperienceText(experienceLevel) }}</p>
		
		<div class="debug-info">
			<h3>Текущее состояние данных:</h3>
			<pre>{{
				JSON.stringify(
					{
						userName,
						userBio,
						selectedTech,
						isSubscribed,
						experienceLevel,
					},
					null,
					2
				)
			}}</pre>
		</div>
	</div>
</template>

<script>
import { ref } from 'vue'
export default {
	name: 'ReactiveDemo',
	setup() {
		const userName = ref('')
		const userBio = ref('')
		const selectedTech = ref('vue')
		const isSubscribed = ref(false)
		const experienceLevel = ref('beginner')
		const getTechName = tech => {
			const techMap = {
				vue: 'Vue.js',
				react: 'React',
				angular: 'Angular',
			}
			return techMap[tech] || tech
		}
		const getExperienceText = level => {
			const levelMap = {
				beginner: 'Начинающий разработчик',
				intermediate: 'Разработчик со средним опытом',
				advanced: 'Опытный разработчик',
			}
			return levelMap[level] || level
		}
		return {
			userName,
			userBio,
			selectedTech,
			isSubscribed,
			experienceLevel,
			getTechName,
			getExperienceText,
		}
	},
}
</script>

<style scoped>
.demo-container {
	max-width: 600px;
	margin: 20px auto;
	padding: 24px;
	border: 1px solid var(--color-border);
	border-radius: 12px;
	background-color: var(--color-background);
	color: var(--color-text);
	box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

.demo-container h2 {
	color: var(--color-heading);
	font-size: 24px;
	font-weight: 600;
	margin-bottom: 16px;
}

.demo-container p {
	line-height: 1.6;
	margin-bottom: 16px;
}

.input-group {
	margin-bottom: 24px;
}

.input-group label {
	display: block;
	margin-bottom: 8px;
	font-weight: 600;
	color: var(--color-heading);
	font-size: 14px;
}

.input-group label > input[type='checkbox'],
.input-group label > input[type='radio'] {
	margin-right: 8px;
}

.text-input,
.text-area,
.select-input {
	width: 100%;
	padding: 10px 12px;
	border: 1px solid var(--color-border);
	border-radius: 8px;
	font-size: 15px;
	background: var(--color-background);
	color: var(--color-text);
	transition: border-color 0.2s ease, background-color 0.2s ease;
}

.text-input:focus,
.text-area:focus,
.select-input:focus {
	outline: none;
	border-color: var(--color-text);
	background: var(--color-background-soft);
}

.text-area {
	resize: vertical;
	min-height: 80px;
}

.input-group p {
	margin-top: 8px;
	font-size: 14px;
	color: var(--color-text);
	opacity: 0.9;
}

.input-group p strong {
	color: var(--color-heading);
	font-weight: 600;
}

/* Radio & Checkbox layout */
.input-group > div {
	display: flex;
	flex-direction: column;
	gap: 8px;
}

.input-group label {
	cursor: pointer;
	user-select: none;
	display: flex;
	align-items: center;
	gap: 6px;
}

.input-group input[type='radio'],
.input-group input[type='checkbox'] {
	appearance: none;
	width: 18px;
	height: 18px;
	border: 1px solid var(--color-border);
	background: var(--color-background);
	border-radius: 4px;
	display: grid;
	place-content: center;
	cursor: pointer;
	transition: all 0.2s ease;
}

.input-group input[type='radio'] {
	border-radius: 50%;
}

.input-group input[type='radio']:checked::before,
.input-group input[type='checkbox']:checked::before {
	content: "";
	width: 8px;
	height: 8px;
	background: var(--color-text);
	border-radius: 50%;
}

.input-group input[type='checkbox']:checked::before {
	border-radius: 2px;
	width: 10px;
	height: 10px;
}

.debug-info {
	margin-top: 32px;
	padding: 18px;
	background-color: var(--color-background-mute);
	border: 1px solid var(--color-border);
	border-radius: 10px;
}

.debug-info h3 {
	color: var(--color-heading);
	font-size: 18px;
	font-weight: 600;
	margin-bottom: 12px;
}

pre {
	background-color: var(--color-background);
	color: var(--color-text);
	padding: 14px;
	border-radius: 8px;
	overflow-x: auto;
	font-family: 'JetBrains Mono', 'Fira Code', Consolas, monospace;
	font-size: 13px;
	line-height: 1.4;
	border: 1px solid var(--color-border);
}
</style>