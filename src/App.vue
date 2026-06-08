<script>
  import { ref } from 'vue';
  const movies = ref([
    { title: 'Inception', year: 2010 },
    { title: 'The Matrix', year: 1999 },
    { title: 'Interstellar', year: 2014 }
  ]);

  const reorderMovies = () => {
    movies.value.sort((a, b) => a.year - b.year);
  };

  const addMovie = (event) => {
    // event.preventDefault();
    const title = event.target[0].value;
    const year = parseInt(event.target[1].value);
    if (title && year) {
      movies.value.push({ title, year });
      event.target[0].value = '';
      event.target[1].value = '';
    }
  }

  const increment = (event) => {
    count.value++;
  };

  const decrement = () => {
    count.value--;
  };
  
</script>

<template>
  <div>
    <h1>Compteur: {{ count }}</h1>
    <p :style="{color: count >= 5 ? 'red' : 'green'}">Le compteur est à {{ count }}</p>
    <button v-on:click="increment" style="background: linear-gradient(135deg, #6a11cb, #2575fc); border: none; padding: 10px 20px; margin: 5px; border: 1px solid #ccc; border-radius: 4px; border-color: skyblue; outline: none; color: white; transition: .2s;">Incrementer</button>
    <button v-on:click="decrement" style="background-color: lightcoral; border: none; padding: 10px 20px; margin: 5px; border: 1px solid #ccc; border-radius: 4px; border-color: skyblue; outline: none;">Decrementer</button>
    <hr>
    <button v-on:click="reorderMovies" style="background-color: lightgreen; border: none; padding: 10px 20px; margin: 5px; border: 1px solid #ccc; border-radius: 4px; border-color: skyblue; outline: none;">Réorganiser</button>
    

    <form action="" @submit.prevent="addMovie" style="display: block; align-items: center; justify-content: center; margin-top: 20px;">
      <div class="form-input">
        <input type="text" name="" id="" placeholder="Titre du film" style="padding: 5px; margin-right: 10px; border: 1px solid #ccc; border-radius: 4px; outline: none;">
        <input type="number" name="" id="" placeholder="Année de sortie" style="padding: 5px; margin-right: 10px; border: 1px solid #ccc; border-radius: 4px; outline: none;">
      </div>
      <button type="submit" style="background-color: lightblue; border: none; padding: 5px 10px; border: 1px solid #ccc; border-radius: 4px; border-color: skyblue; outline: none;">Ajouter</button>
    </form>

    <ul>
      <li v-for="movie in movies" :key="movie.title">
        {{ movie.title }} ({{ movie.year }})
        <button v-on:click="movies.splice(movies.indexOf(movie), 1)" style="background-color: lightgray; border: none; padding: 5px 10px; border: 1px solid #ccc; border-radius: 4px; border-color: skyblue; outline: none; margin-top: 7px;">Supprimer</button>
      </li>
    </ul>

  </div>

</template>

<style scoped>
  .form-input  {
    display: flex;
    align-items:   center;
    margin-bottom: 10px;
  }
</style>
