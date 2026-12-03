<template>
  <div class="container">
    <h1>🎬 IronContacts</h1>

    <div class="actions">
      <button class="btn-primary" @click="addRandomContact">Add Random Contact</button>
      <button class="btn-secondary" @click="sortByPopularity">Sort by Popularity</button>
      <button class="btn-secondary" @click="sortByName">Sort by Name</button>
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
          <td class="name-cell">{{ contact.name }}</td>
          <td>{{ contact.popularity.toFixed(2) }}</td>
          <td class="trophy-cell">{{ contact.wonOscar ? '🏆' : '' }}</td>
          <td class="trophy-cell">{{ contact.wonEmmy ? '🏆' : '' }}</td>
          <td>
            <button class="btn-delete" @click="deleteContact(contact.id)">Delete</button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import allContacts from './contacts.json';

const contacts = ref(allContacts.slice(0, 5));

const addRandomContact = () => {
  const remainingContacts = allContacts.filter(
    (contact) => !contacts.value.some((c) => c.id === contact.id)
  );

  if (remainingContacts.length === 0) return;

  const randomIndex = Math.floor(Math.random() * remainingContacts.length);
  contacts.value.push(remainingContacts[randomIndex]);
};

const sortByPopularity = () => {
  contacts.value.sort((a, b) => b.popularity - a.popularity);
};

const sortByName = () => {
  contacts.value.sort((a, b) => a.name.localeCompare(b.name));
};

const deleteContact = (id) => {
  contacts.value = contacts.value.filter((contact) => contact.id !== id);
};
</script>

<style>
body {
  background-color: #f4f6f9;
  margin: 0;
  padding: 20px;
}

.container {
  max-width: 900px;
  margin: 0 auto;
  background: #ffffff;
  padding: 30px;
  border-radius: 12px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.08);
  text-align: center;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

h1 {
  color: #1e293b;
  margin-bottom: 24px;
}

.actions {
  display: flex;
  justify-content: center;
  gap: 12px;
  margin-bottom: 24px;
  flex-wrap: wrap;
}

button {
  padding: 10px 18px;
  border: none;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.1s ease, opacity 0.2s ease;
}

button:hover {
  opacity: 0.9;
  transform: translateY(-1px);
}

.btn-primary {
  background-color: #2563eb;
  color: white;
}

.btn-secondary {
  background-color: #e2e8f0;
  color: #1e293b;
}

.btn-delete {
  background-color: #ef4444;
  color: white;
  padding: 6px 12px;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th {
  background-color: #f8fafc;
  color: #475569;
  font-weight: 700;
  text-transform: uppercase;
  font-size: 0.85rem;
  letter-spacing: 0.05em;
}

th, td {
  padding: 14px 10px;
  border-bottom: 1px solid #e2e8f0;
}

.avatar {
  width: 65px;
  height: 85px;
  object-fit: cover;
  border-radius: 6px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.15);
}

.name-cell {
  font-weight: 600;
  color: #0f172a;
}

.trophy-cell {
  font-size: 1.4rem;
}
</style>