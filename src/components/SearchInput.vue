<template>
	<div class="search-container">
		<label v-if="label">{{ label }}</label>
		<input
			:value="modelValue"
			@input="$emit('update:modelValue', $event.target.value)"
			:placeholder="placeholder"
			class="search-input"
			type="text"
		/>
		<button
			v-if="modelValue"
			@click="$emit('update:modelValue', '')"
			class="clear-btn"
		>
			×
		</button>
		
		<div class="search-actions">
			<button @click="$emit('search')">Найти</button>
			<button @click="$emit('reset')">Сбросить</button>
		</div>
	</div>
</template>

<script>
export default {
	name: 'SearchInput',
	props: {
		modelValue: {
			type: String,
			default: '',
		},
		label: {
			type: String,
			default: '',
		},
		placeholder: {
			type: String,
			default: 'Поиск...',
		},
	},
	emits: ['update:modelValue', 'search', 'reset'],
}
</script>

<style scoped>
/* Основные стили контейнера */
.search-container {
	position: relative;
	margin: 24px 0;
	max-width: 600px;
	font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

/* Метка поиска */
.search-label {
	display: block;
	margin-bottom: 8px;
	font-size: 14px;
	font-weight: 600;
	color: #333;
	letter-spacing: 0.5px;
	text-transform: uppercase;
}

/* Обертка для инпута */
.search-input-wrapper {
	position: relative;
	display: flex;
	align-items: center;
	margin-bottom: 4px;
	box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
	border-radius: 8px;
	transition: box-shadow 0.3s ease;
}

.search-input-wrapper:focus-within {
	box-shadow: 0 4px 12px rgba(0, 0, 0, 0.12);
}

/* Поле ввода */
.search-input {
	width: 100%;
	padding: 14px 48px 14px 20px;
	border: 2px solid #e0e0e0;
	border-radius: 8px;
	font-size: 16px;
	background-color: #fff;
	color: #222;
	transition: all 0.3s ease;
	outline: none;
}

.search-input:hover {
	border-color: #b0b0b0;
}

.search-input:focus {
	border-color: #555;
	background-color: #fafafa;
}

.search-input::placeholder {
	color: #888;
	font-weight: 400;
}

/* Иконка поиска */
.search-icon {
	position: absolute;
	right: 16px;
	color: #666;
	font-size: 16px;
	pointer-events: none;
	opacity: 0.7;
}

/* Кнопка очистки */
.clear-btn {
	position: absolute;
	right: 40px;
	top: 50%;
	transform: translateY(-50%);
	background: #666;
	color: white;
	border: none;
	width: 24px;
	height: 24px;
	border-radius: 50%;
	font-size: 18px;
	font-weight: 300;
	cursor: pointer;
	display: flex;
	align-items: center;
	justify-content: center;
	transition: all 0.2s ease;
	z-index: 2;
}

.clear-btn:hover {
	background: #444;
	transform: translateY(-50%) scale(1.1);
}

.clear-btn:active {
	transform: translateY(-50%) scale(0.95);
}

/* Контейнер для кнопок действий */
.search-actions {
	display: flex;
	gap: 12px;
	margin-top: 16px;
}

/* Общие стили кнопок */
.search-actions button {
	padding: 10px 24px;
	border: none;
	border-radius: 6px;
	font-size: 14px;
	font-weight: 600;
	cursor: pointer;
	display: flex;
	align-items: center;
	gap: 8px;
	transition: all 0.3s ease;
	letter-spacing: 0.3px;
	text-transform: uppercase;
}

/* Кнопка поиска */
.search-btn {
	background: linear-gradient(135deg, #333 0%, #555 100%);
	color: white;
	box-shadow: 0 2px 6px rgba(0, 0, 0, 0.15);
}

.search-btn:hover {
	background: linear-gradient(135deg, #222 0%, #444 100%);
	box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
	transform: translateY(-1px);
}

.search-btn:active {
	transform: translateY(0);
	box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

/* Кнопка сброса */
.reset-btn {
	background: #fff;
	color: #555;
	border: 2px solid #ddd;
	box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}

.reset-btn:hover {
	background: #f5f5f5;
	border-color: #bbb;
	color: #333;
	box-shadow: 0 4px 8px rgba(0, 0, 0, 0.08);
	transform: translateY(-1px);
}

.reset-btn:active {
	transform: translateY(0);
	box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);
}

/* Иконки в кнопках */
.btn-icon {
	font-size: 16px;
	font-weight: 400;
	transition: transform 0.3s ease;
}

.search-btn .btn-icon {
	transform: translateX(0);
}

.search-btn:hover .btn-icon {
	transform: translateX(2px);
}

.reset-btn:hover .btn-icon {
	transform: rotate(45deg);
}

/* Адаптивность */
@media (max-width: 640px) {
	.search-container {
		margin: 16px 0;
	}
	
	.search-input {
		padding: 12px 44px 12px 16px;
		font-size: 15px;
	}
	
	.search-actions {
		flex-direction: column;
		gap: 10px;
	}
	
	.search-actions button {
		justify-content: center;
		padding: 12px;
	}
	
	.clear-btn {
		right: 36px;
	}
}
</style>