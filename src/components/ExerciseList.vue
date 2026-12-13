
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

// Eingabefelder für eine neue Übung
const newName = ref('')
const newCategory = ref('Kraft')

// Alle Übungen vom Backend laden (GET /api/exercises)
async function loadExercises() {
  try {
    const response = await fetch(`${BACKEND_URL}/api/exercises`)
    exercises.value = await response.json()
    fehler.value = ''
  } catch (e) {
    fehler.value = 'Übungen konnten nicht vom Backend geladen werden.'
  }
}

// Neue Übung ans Backend schicken (POST /api/exercises), danach Liste neu laden
async function addExercise() {
  if (newName.value.trim() === '') { return }
  try {
    await fetch(`${BACKEND_URL}/api/exercises`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name: newName.value.trim(), category: newCategory.value })
    })
    newName.value = ''
    await loadExercises()
  } catch (e) {
    fehler.value = 'Übung konnte nicht gespeichert werden.'
  }
}

onMounted(() => { loadExercises() })

</script>

<template>
  <section class="exercise-list">

    <h2>Meine Übungen</h2>

    <!-- Formular: neue Übung anlegen -->
    <form class="new-exercise" @submit.prevent="addExercise">
      <input v-model="newName" placeholder="Name der Übung" />
      <select v-model="newCategory">
        <option value="Kraft">Kraft</option>
        <option value="Cardio">Cardio</option>
        <option value="Isometric Hold">Isometric Hold</option>
      </select>
      <button type="submit">Hinzufügen</button>
    </form>

    <p v-if="fehler">{{ fehler }}</p>
    <p v-else-if="exercises.length === 0">Noch keine Übungen gespeichert.</p>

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

.new-exercise {
  display: flex;
  gap: 8px;
  margin-bottom: 20px;
}

.new-exercise input {
  flex: 1;
  padding: 8px;
}

.new-exercise select,
.new-exercise button {
  padding: 8px 12px;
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
