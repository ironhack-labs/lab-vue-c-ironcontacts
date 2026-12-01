<script setup>
import contactsData from "./contacts.json";
import { ref } from "vue";

const contacts = ref(contactsData.slice(0, 5));

function addRandomContact() {
  const remainingContacts = contactsData.filter(
    (c) => !contacts.value.some((displayed) => displayed.name === c.name)
  );

  if (remainingContacts.length === 0) return;

  const randomIndex = Math.floor(Math.random() * remainingContacts.length);

  contacts.value.push(remainingContacts[randomIndex]);
}

function sortByName() {
  contacts.value = [...contacts.value].sort((a, b) =>
    a.name.localeCompare(b.name)
  );
}

function sortByPopularity() {
  contacts.value = [...contacts.value].sort(
    (a, b) => b.popularity - a.popularity
  );
}

function deleteContact(contactId) {
  contacts.value = contacts.value.filter((c) => c.id !== contactId);
}
</script>

<template>
  <h1>IronContacts</h1>

<button v-on:click="addRandomContact" class="button">Add Random Contact</button>
<button v-on:click="sortByPopularity" class="button">Sort by Popularity</button>
<button v-on:click="sortByName" class="button">Sort by Name</button>

  <table>
    <thead>
      <tr>
        <th>Picture</th>
        <th>Name</th>
        <th>Popularity</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="contact in contacts" :key="contact.id">
        <td><img :src="contact.pictureUrl" :alt="contact.fullName" class="contact-image" /></td>
        <td>{{ contact.name }}</td>
        <td>{{ contact.popularity }}</td>
        <td>{{ contact.wonEmmy ? '🌟' : '' }}</td>
        <td>{{ contact.wonOscar ? '🏆' : '' }}</td>
        <td>
          <button @click="deleteContact(contact.id)" class="btn-delete">Delete</button>
        </td>
      </tr>
    </tbody>
  </table>
</template>

<style>
.btn-delete {
  border-color: #e63946;
  color: #e63946;
  padding: 6px 14px;
}

.app {
  max-width: 900px;
  margin: 0 auto;
  padding: 40px 20px;
  text-align: center;
}

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 20px;
}

th,
td {
  border: 1px solid #ddd;
  padding: 8px;
  text-align: left;
} 

tr, th {
  background-color: #f2f2f2;
  font-weight: bold;
  font-size: 1.2rem;
}

h1 {
  color: purple;
  font-size: 2.5rem;
  margin-bottom: 20px;
  display: flex;
  justify-content: center;
}

.button {
  margin: 5px;
  padding: 10px 20px;
  font-size: 1rem;
  cursor: pointer;
  display: inline-block;
  justify-content: center;
  background-color: #6c63ff;
  color: white;
}

.contact-image {
  width: 100px;
  height: 100px;
  object-fit: cover;
}
</style>
