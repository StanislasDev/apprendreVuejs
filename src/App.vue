<script setup>
import { computed, ref } from 'vue';

const newTodo = ref('');
const hideCompleted = ref(false); // Variable pour contrôler l'affichage des tâches terminées
const todos = ref([
  { title: 'Faire les courses', completed: true, date: 1 },
  { title: 'Aller à la gym', completed: true, date: 2 },
  { title: 'Lire un livre', completed: false, date: 3 }
])

const addTodo = () => { // Fonction pour ajouter une nouvelle tâche
  todos.value.push({
    title: newTodo.value,
    completed: false,
    date: Date.now()
  })
  newTodo.value = '' // Nettoie le champ de saisie après l'ajout
}

  const sortedTodos = computed(() => {
    const sortedTodo = todos.value.toSorted((a, b) => a.completed > b.completed ? 1 : -1)
    
    if (hideCompleted.value === true) {
      return sortedTodo.filter(t => t.completed === false) // Filtre les tâches pour n'afficher que celles qui ne sont pas terminées
    }
    return sortedTodo;
  })

  const remainingTodos = computed(() => {
    return todos.value.filter(t => t.completed === false).length // Calcule le nombre de tâches restantes
  })

</script>

<template>
  <form action="" style="position: relative; margin-bottom: 1em;" @submit.prevent="addTodo">
    <fieldset role="group" style="border: none; padding: 0; margin: 0; display: flex;">
      <input v-model="newTodo" type="text" placeholder="Entrer une tâche" style="flex: 0.2; padding: 1em; margin-right: 0.5em; border: 1px solid #ccc; border-radius: 4px; background: rgba(25, 30, 17, 0.7); color: #fff; position: relative; z-index: 1; transition: all 0.3s ease;">
      <button :disabled="!newTodo.trim()" style="padding: 1em; background: #007bff; color: #fff; border: none; border-radius: 65% 35% 50% 50% / 0% 100% 0% 100%; cursor: pointer; transition: background 0.3s ease; position: absolute; z-index: 2; left: 17%;">Ajouter</button>
    </fieldset>
  </form>
  <div v-if="todos.length === 0">Vous n'avez pas de tâche à faire :(</div>
  <div v-else>
    <ul>
      <li v-for="todo in sortedTodos" :key="todo.date">
        <label>
          <input type="checkbox" v-model="todo.completed">
          <span :class="{ completed: todo.completed }">{{ todo.title }}</span>
        </label>
      </li>
    </ul>

    <label>
      <input type="checkbox" v-model="hideCompleted">
      <span> Masquer les tâches terminées</span>
    </label>
    <p v-if="remainingTodos > 0">Nombre de tâches restantes: <strong>{{ remainingTodos }}</strong></p>
  </div>
</template>

<style>
  .completed {
    opacity: 0.6;
    text-decoration: line-through;
    color: #383636;
  }
</style>