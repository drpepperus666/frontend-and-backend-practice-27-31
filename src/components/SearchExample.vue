<template>
	<div>
		<h2>Поиск пользователей</h2>
		
		<SearchInput
			v-model="searchQuery"
			label="Поиск по имени:"
			placeholder="Введите имя пользователя..."
			@search="performSearch"
			@reset="resetSearch"
		/>
		<p>Текущий запрос: "{{ searchQuery }}"</p>
		<div v-if="searchResults.length">
			<h3>Результаты поиска:</h3>
			<ul>
				<li v-for="user in searchResults" :key="user.id">
					{{ user.name }} - {{ user.email }}
				</li>
			</ul>
		</div>
		<div v-else-if="searchQuery">
			<p>Результатов не найдено</p>
		</div>
	</div>
</template>

<script>
import SearchInput from './SearchInput.vue'
import { ref, computed } from 'vue'

export default {
	components: {
		SearchInput,
	},
	setup() {
		const searchQuery = ref('')
		const users = ref([
			{ id: 1, name: 'Анна', email: 'anna@test.com' },
			{ id: 2, name: 'Борис', email: 'boris@test.com' },
			{ id: 3, name: 'Виктор', email: 'victor@test.com' },
		])

		const searchResults = computed(() => {
			if (!searchQuery.value) return []
			return users.value.filter(user =>
				user.name.toLowerCase().includes(searchQuery.value.toLowerCase())
			)
		})

		const performSearch = () => {
			console.log('Выполняем поиск:', searchQuery.value)
		}

		const resetSearch = () => {
			searchQuery.value = ''
		}

		return {
			searchQuery,
			searchResults,
			performSearch,
			resetSearch,
		}
	},
}
</script>

<style scoped>
div {
	padding: 24px;
	background: var(--color-background);
	color: var(--color-text);
	font-family: inherit;
}

h2 {
	color: var(--color-heading);
	font-size: 24px;
	font-weight: 600;
	margin-bottom: 20px;
}

p {
	margin: 12px 0;
	line-height: 1.6;
}

p:first-of-type {
	font-style: italic;
	opacity: 0.85;
	background: var(--color-background-mute);
	padding: 8px 12px;
	border-radius: 6px;
	border: 1px solid var(--color-border);
	display: inline-block;
}

h3 {
	color: var(--color-heading);
	font-size: 20px;
	font-weight: 600;
	margin: 24px 0 16px;
}

ul {
	list-style: none;
	padding: 0;
	margin: 0;
}

li {
	padding: 14px 16px;
	border: 1px solid var(--color-border);
	margin: 8px 0;
	border-radius: 8px;
	background-color: var(--color-background-soft);
	transition: background-color 0.2s ease, border-color 0.2s ease;
}

li:hover {
	background-color: var(--color-background-mute);
	border-color: var(--color-border-hover);
}

/* Состояние "нет результатов" */
div:has(> p:contains('Результатов не найдено')) {
	margin-top: 16px;
}

div:has(> p:contains('Результатов не найдено')) p {
	color: var(--color-text);
	opacity: 0.7;
	font-style: italic;
	padding: 12px;
	background: var(--color-background-mute);
	border-radius: 8px;
	border: 1px dashed var(--color-border);
	display: inline-block;
}
</style>