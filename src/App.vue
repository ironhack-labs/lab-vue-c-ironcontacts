<template>
  <div class="app">
    <h1>🎬 Iron Contacts</h1>

    <div class="actions">
      <button class="btn btn-add" @click="addRandomContact" :disabled="remainingContacts.length === 0">
        ➕ Add Random Contact
      </button>
      <button class="btn btn-sort" @click="sortByName">🔤 Sort by Name</button>
      <button class="btn btn-sort" @click="sortByPopularity">⭐ Sort by Popularity</button>
    </div>

    <table v-if="contacts.length">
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
          <td class="trophy-cell">{{ contact.wonOscar ? '🏆' : '' }}</td>
          <td class="trophy-cell">{{ contact.wonEmmy ? '🏆' : '' }}</td>
          <td>
            <button class="btn btn-delete" @click="removeContact(contact.id)">🗑️ Delete</button>
          </td>
        </tr>
      </tbody>
    </table>

    <p v-else class="empty-msg">No contacts to display.</p>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";
import allContacts from "./contacts.json";

// Iteration 1: first 5 contacts
const contacts = ref(allContacts.slice(0, 5));

// Contacts not currently shown (used as the pool for "Add Random Contact")
const remainingContacts = computed(() =>
  allContacts.filter((c) => !contacts.value.some((shown) => shown.id === c.id))
);

// Iteration 3: Add a random contact from the remaining pool
function addRandomContact() {
  const pool = remainingContacts.value;
  if (pool.length === 0) return;
  const randomIndex = Math.floor(Math.random() * pool.length);
  const randomContact = pool[randomIndex];
  contacts.value = [...contacts.value, randomContact];
}

// Iteration 4: Sort by name (alphabetically) and by popularity (highest first)
function sortByName() {
  contacts.value = [...contacts.value].sort((a, b) => a.name.localeCompare(b.name));
}

function sortByPopularity() {
  contacts.value = [...contacts.value].sort((a, b) => b.popularity - a.popularity);
}

// Iteration 5: Remove a contact by id
function removeContact(id) {
  contacts.value = contacts.value.filter((c) => c.id !== id);
}
</script>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  background: linear-gradient(135deg, #1b1033 0%, #2b1055 45%, #4a1c6e 100%);
  min-height: 100vh;
  color: #f5f3ff;
}

.app {
  max-width: 960px;
  margin: 0 auto;
  padding: 2.5rem 1.5rem 4rem;
}

h1 {
  text-align: center;
  font-size: 2.4rem;
  margin-bottom: 1.5rem;
  background: linear-gradient(90deg, #ffd166, #ff6b6b, #c77dff);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  text-shadow: 0 0 25px rgba(255, 209, 102, 0.25);
  letter-spacing: 0.5px;
}

.actions {
  display: flex;
  justify-content: center;
  gap: 0.75rem;
  margin-bottom: 2rem;
  flex-wrap: wrap;
}

.btn {
  border: none;
  border-radius: 999px;
  padding: 0.65rem 1.4rem;
  font-size: 0.95rem;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.15s ease, box-shadow 0.15s ease, opacity 0.15s ease;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.25);
}

.btn:hover {
  transform: translateY(-2px);
}

.btn:active {
  transform: translateY(0);
}

.btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
  transform: none;
}

.btn-add {
  background: linear-gradient(90deg, #06d6a0, #1b998b);
  color: #06281f;
}

.btn-sort {
  background: linear-gradient(90deg, #4cc9f0, #4361ee);
  color: #0a1446;
}

.btn-delete {
  background: linear-gradient(90deg, #ff5d8f, #ff2e63);
  color: #2b0012;
  padding: 0.4rem 0.9rem;
  font-size: 0.85rem;
}

table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  background: rgba(255, 255, 255, 0.06);
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.35);
  backdrop-filter: blur(6px);
}

thead tr {
  background: rgba(255, 255, 255, 0.1);
}

th {
  text-align: left;
  padding: 0.9rem 1rem;
  font-size: 0.85rem;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: #ffd166;
}

td {
  padding: 0.75rem 1rem;
  border-top: 1px solid rgba(255, 255, 255, 0.08);
  vertical-align: middle;
}

tbody tr {
  transition: background 0.15s ease;
}

tbody tr:hover {
  background: rgba(255, 255, 255, 0.08);
}

.avatar {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  object-fit: cover;
  border: 2px solid #ffd166;
  box-shadow: 0 0 12px rgba(255, 209, 102, 0.4);
}

.trophy-cell {
  font-size: 1.3rem;
  text-align: center;
}

.empty-msg {
  text-align: center;
  opacity: 0.7;
  margin-top: 3rem;
  font-size: 1.1rem;
}
</style>
