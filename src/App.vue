<template>
  <div class="app">
    <h1>IronContacts</h1>

    <div class="buttons">
      <button @click="addRandomContact">Add Random Contact</button>
      <button @click="sortByPopularity">Sort by popularity</button>
      <button @click="sortByName">Sort by name</button>
    </div>

    <table>
      <thead>
        <tr>
          <th>Picture</th>
          <th>Name</th>
          <th>Popularity</th>
          <th>Won an Oscar</th>
          <th>Won an Emmy</th>
          <th>Actions</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="contact in contacts" :key="contact.id">
          <td>
            <img :src="contact.pictureUrl" :alt="contact.name" class="avatar" />
          </td>
          <td>{{ contact.name }}</td>
          <td>{{ contact.popularity.toFixed(2) }}</td>
          <td>{{ contact.wonOscar ? "🏆" : "" }}</td>
          <td>{{ contact.wonEmmy ? "🏆" : "" }}</td>
          <td>
            <button class="delete-btn" @click="deleteContact(contact.id)">
              Delete
            </button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>

</template>

<script setup>
import { ref } from "vue";
import allContacts from "./contacts.json";

// Iteration 1 : Afficher les 5 premiers contacts
const contacts = ref(allContacts.slice(0, 5));

// Iteration 3 : Ajouter un contact aléatoire parmi ceux non affichés
function addRandomContact() {
  const remainingContacts = allContacts.filter(
    (contact) => !contacts.value.some((c) => c.id === contact.id)
  );
  if (remainingContacts.length === 0) return;

  const randomIndex = Math.floor(Math.random() * remainingContacts.length);
  contacts.value.push(remainingContacts[randomIndex]);
}

// Iteration 4 : Trier par popularité (décroissant) ou par nom (alphabétique)
function sortByPopularity() {
  contacts.value = [...contacts.value].sort(
    (a, b) => b.popularity - a.popularity
  );
}

function sortByName() {
  contacts.value = [...contacts.value].sort((a, b) =>
    a.name.localeCompare(b.name)
  );
}

// Iteration 5 : Supprimer un contact par son id
function deleteContact(id) {
  contacts.value = contacts.value.filter((contact) => contact.id !== id);
}
</script>

<style scoped>
.app {
  max-width: 850px;
  margin: 2rem auto;
  text-align: center;
  font-family: Arial, sans-serif;
}

.buttons {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

button {
  padding: 0.6rem 1rem;
  border: 1px solid #ccc;
  border-radius: 6px;
  background-color: #f8f9fa;
  cursor: pointer;
  font-weight: 600;
}

button:hover {
  background-color: #e2e6ea;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th,
td {
  padding: 0.75rem;
  border-bottom: 1px solid #ddd;
  vertical-align: middle;
}

.avatar {
  width: 60px;
  height: auto;
  border-radius: 6px;
}

.delete-btn {
  background-color: #ffeded;
  border-color: #f5c2c7;
  color: #842029;
}
</style>
