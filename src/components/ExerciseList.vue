
<script setup lang="ts">
import { ref, onMounted } from 'vue'

// Beschreibt den Aufbau einer Übung.
// Jede Übung benötigt eine ID, einen Namen
// und eine Kategorie.
interface Exercise {
  id: number
  name: string
  category: string
}

// Adresse des Backends: auf Render aus der Umgebungsvariable,
// lokal fällt sie auf localhost:8080 zurück.
const BACKEND_URL = import.meta.env.VITE_BACKEND_BASE_URL || 'http://localhost:8080'

// Die Übungen kommen jetzt aus dem Backend (GET /api/exercises).
const exercises = ref<Exercise[]>([])
const fehler = ref('')

onMounted(async () => {
  try {
    const response = await fetch(`${BACKEND_URL}/api/exercises`)
    exercises.value = await response.json()
  } catch (e) {
    fehler.value = 'Übungen konnten nicht vom Backend geladen werden.'
  }
})

</script>

<template>
  <section class="exercise-list">

    <h2>Meine Übungen</h2>

    <p v-if="fehler">{{ fehler }}</p>

    <!-- v-for durchläuft alle Übungen in der Liste -->
    <ul>
      <li
        v-for="exercise in exercises"
        :key="exercise.id"
      >
        <strong>{{ exercise.name }}</strong>
        <span>{{ exercise.category }}</span>
      </li>
    </ul>

  </section>
</template>

<style scoped>
.exercise-list {
  margin-top: 30px;
}

h2 {
  margin-bottom: 20px;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 18px;
  margin-bottom: 12px;
  background-color: #eef5f1;
  border-radius: 10px;
  color: #1b3026;
}

span {
  color: #476456;
}
</style>
