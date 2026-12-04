<template>
  <main class="directory">
    <h1>IronContacts</h1>

    <div class="actions">
      <button
        class="primary"
        type="button"
        :disabled="remainingContacts.length === 0"
        @click="addRandomContact"
      >
        Add Random Contact
      </button>
      <button type="button" @click="sortByName">Sort by Name</button>
      <button type="button" @click="sortByPopularity">
        Sort by Popularity
      </button>
    </div>

    <div class="table-wrap">
      <table aria-label="IronContacts">
        <thead>
          <tr>
            <th scope="col">Picture</th>
            <th scope="col">Name</th>
            <th scope="col">Popularity</th>
            <th scope="col">Won an Oscar</th>
            <th scope="col">Won an Emmy</th>
            <th scope="col">Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="contact in contacts" :key="contact.id">
            <td>
              <img :src="contact.pictureUrl" alt="" width="56" height="72" />
            </td>
            <th scope="row">{{ contact.name }}</th>
            <td class="popularity">{{ contact.popularity.toFixed(2) }}</td>
            <td>
              <span v-if="contact.wonOscar" role="img" aria-label="Oscar winner"
                >🏆</span
              >
            </td>
            <td>
              <span v-if="contact.wonEmmy" role="img" aria-label="Emmy winner"
                >🏆</span
              >
            </td>
            <td>
              <button
                class="delete"
                type="button"
                :aria-label="'Delete ' + contact.name"
                @click="deleteContact(contact.id)"
              >
                Delete
              </button>
            </td>
          </tr>
          <tr v-if="contacts.length === 0">
            <td colspan="6">No contacts to display.</td>
          </tr>
        </tbody>
      </table>
    </div>
  </main>
</template>

<script setup>
import { computed, ref } from "vue";
import allContacts from "./contacts.json";

const contacts = ref(allContacts.slice(0, 5));

const remainingContacts = computed(() => {
  const visibleIds = new Set(contacts.value.map((contact) => contact.id));
  return allContacts.filter((contact) => !visibleIds.has(contact.id));
});

function addRandomContact() {
  const available = remainingContacts.value;
  if (available.length === 0) return;

  const index = Math.floor(Math.random() * available.length);
  contacts.value.push(available[index]);
}

function sortByName() {
  contacts.value.sort((first, second) =>
    first.name.localeCompare(second.name, "en"),
  );
}

function sortByPopularity() {
  contacts.value.sort((first, second) => second.popularity - first.popularity);
}

function deleteContact(id) {
  contacts.value = contacts.value.filter((contact) => contact.id !== id);
}
</script>

<style>
:root {
  font-family: system-ui, sans-serif;
  color: #f9f4e8;
  background: #14131a;
  color-scheme: dark;
}

body {
  margin: 0;
  background: radial-gradient(ellipse at top, #302333, transparent 70%);
  min-height: 100vh;
}

.directory {
  max-width: 62rem;
  margin-inline: auto;
  padding: clamp(1rem, 5vw, 4rem);
}

h1 {
  margin: 0 0 1.5rem;
  font:
    normal clamp(2.5rem, 7vw, 4.5rem) Georgia,
    serif;
  color: #ffe1a0;
}

.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-bottom: 1.5rem;
}

button {
  padding: 0.6rem 0.9rem;
  border: 1px solid #6c5a74;
  border-radius: 0.5rem;
  background: #302638;
  color: inherit;
  font: inherit;
  cursor: pointer;
}

button:hover:not(:disabled) {
  filter: brightness(1.2);
}

button:focus-visible,
.table-wrap:focus-visible {
  outline: 2px solid #ffe1a0;
  outline-offset: 3px;
}

button:disabled {
  opacity: 0.5;
  cursor: default;
}

.primary {
  background: #ffe1a0;
  border-color: #ffe1a0;
  color: #271b21;
  font-weight: 650;
}

.table-wrap {
  overflow-x: auto;
  border: 1px solid #514457;
  border-radius: 0.85rem;
  background: #1d1922;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th,
td {
  padding: 0.75rem 1rem;
  text-align: center;
}

thead {
  background: #302638;
  color: #ffe1a0;
  white-space: nowrap;
}

th:nth-child(2),
th[scope="row"] {
  text-align: left;
}

tbody tr {
  border-top: 1px solid #3c3242;
}

tbody tr:nth-child(even) {
  background: #25202a;
}

img {
  display: block;
  margin-inline: auto;
  border-radius: 0.4rem;
  object-fit: cover;
  background: #382e3f;
}

.popularity {
  font-variant-numeric: tabular-nums;
}

.delete {
  background: #39232c;
  border-color: #76505d;
  color: #ffd5dd;
}
</style>
