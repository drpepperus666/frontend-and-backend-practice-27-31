<template>
  <div class="demo-container">
    <h2>Пример 2: Условный рендеринг и списки</h2>
    
    <div class="add-form">
      <input
        v-model="newTechName"
        placeholder="Введите название технологии"
        class="text-input"
        @keyup.enter="addTechnology"
      />
      <button @click="addTechnology" class="add-button">Добавить</button>
    </div>
    
    <div class="controls">
      <button @click="showCompleted = !showCompleted" class="toggle-button">
        {{ showCompleted ? "Скрыть" : "Показать" }} завершенные
      </button>
      <button @click="sortBy = sortBy === 'name' ? 'date' : 'name'" class="toggle-button">
        Сортировать по: {{ sortBy === "name" ? "названию" : "дате" }}
      </button>
    </div>
    
    <div v-if="technologies.length === 0" class="empty-state">
      <p>Список технологий пуст. Добавьте первую технологию!</p>
    </div>
    
    <div v-else class="tech-list">
      <div
        v-for="tech in sortedTechnologies"
        :key="tech.id"
        class="tech-item"
        :class="{ completed: tech.completed }"
      >
        <div class="tech-info">
          <h3>{{ tech.name }}</h3>
          <span class="tech-date">Добавлено: {{ formatDate(tech.createdAt) }} </span>
        </div>
        <div class="tech-actions">
          
          <button
            v-show="!tech.completed"
            @click="completeTechnology(tech.id)"
            class="complete-button"
          >
            Завершить
          </button>
          <button @click="removeTechnology(tech.id)" class="remove-button">Удалить</button>
        </div>
      </div>
    </div>
    
    <div class="stats">
      <h3>Статистика:</h3>
      <p>Всего технологий: {{ technologies.length }}</p>
      <p>Активных: {{ activeCount }}</p>
      <p>Завершенных: {{ completedCount }}</p>
      
      <div v-if="completedCount > 0" class="progress-section">
        <p>Прогресс: {{ progressPercentage }}%</p>
        <div class="progress-bar">
          <div class="progress-fill" :style="{ width: progressPercentage + '%' }"></div>
        </div>
      </div>
      <div v-else>
        <p>Начните изучать технологии чтобы увидеть прогресс!</p>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed } from "vue";
export default {
  name: "ConditionalListDemo",
  setup() {
    const newTechName = ref("");
    const technologies = ref([]);
    const showCompleted = ref(true);
    const sortBy = ref("date");
    const activeCount = computed(() => technologies.value.filter((tech) => !tech.completed).length);
    const completedCount = computed(
      () => technologies.value.filter((tech) => tech.completed).length
    );
    const progressPercentage = computed(() => {
      if (technologies.value.length === 0) return 0;
      return Math.round((completedCount.value / technologies.value.length) * 100);
    });
    const sortedTechnologies = computed(() => {
      const techsToShow = showCompleted.value
        ? technologies.value
        : technologies.value.filter((tech) => !tech.completed);
      return [...techsToShow].sort((a, b) => {
        if (sortBy.value === "name") {
          return a.name.localeCompare(b.name);
        } else {
          return new Date(b.createdAt) - new Date(a.createdAt);
        }
      });
    });
    const addTechnology = () => {
      if (!newTechName.value.trim()) return;
      technologies.value.push({
        id: Date.now(),
        name: newTechName.value.trim(),
        completed: false,
        createdAt: new Date().toISOString(),
      });
      newTechName.value = "";
    };
    const removeTechnology = (id) => {
      technologies.value = technologies.value.filter((tech) => tech.id !== id);
    };
    const completeTechnology = (id) => {
      const tech = technologies.value.find((tech) => tech.id === id);
      if (tech) {
        tech.completed = true;
      }
    };
    const formatDate = (dateString) => {
      return new Date(dateString).toLocaleDateString("ru-RU");
    };
    return {
      newTechName,
      technologies,
      showCompleted,
      sortBy,
      activeCount,
      completedCount,
      progressPercentage,
      sortedTechnologies,
      addTechnology,
      removeTechnology,
      completeTechnology,
      formatDate,
    };
  },
};
</script>

<style scoped>
.demo-container {
  max-width: 600px;
  margin: 20px auto;
  padding: 20px;
  color: var(--color-text);
  background: var(--color-background);
  border-radius: 8px;
}

.add-form {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.text-input {
  flex: 1;
  padding: 8px;
  border: 1px solid var(--color-border);
  border-radius: 4px;
  background: var(--color-background);
  color: var(--color-text);
}

.add-button,
.toggle-button {
  padding: 8px 16px;
  background-color: var(--color-text);
  color: var(--color-background);
  border: 1px solid var(--color-border);
  border-radius: 4px;
  cursor: pointer;
  font-weight: 600;
}

.add-button:hover,
.toggle-button:hover {
  background-color: var(--color-border-hover);
  color: var(--color-text);
}

.controls {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.tech-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.tech-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px;
  border: 1px solid var(--color-border);
  border-radius: 8px;
  background-color: var(--color-background-soft);
}

.tech-item.completed {
  background-color: var(--color-background-mute);
  border-color: var(--color-border);
  opacity: 0.9;
}

.tech-info h3 {
  margin: 0 0 5px 0;
  color: var(--color-heading);
}

.tech-date {
  font-size: 12px;
  color: var(--color-text);
  opacity: 0.7;
}

.tech-actions {
  display: flex;
  gap: 5px;
}

.complete-button,
.remove-button {
  padding: 5px 10px;
  background-color: transparent;
  color: var(--color-text);
  border: 1px solid var(--color-border);
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.complete-button:hover,
.remove-button:hover {
  background-color: var(--color-border-hover);
}

.empty-state {
  text-align: center;
  padding: 40px;
  color: var(--color-text);
  opacity: 0.7;
}

.stats {
  margin-top: 30px;
  padding: 20px;
  background-color: var(--color-background-mute);
  border-radius: 8px;
}

.progress-bar {
  width: 100%;
  height: 20px;
  background-color: var(--color-border);
  border-radius: 10px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background-color: var(--color-text);
  opacity: 0.6;
  transition: width 0.3s ease;
}
</style>