
<template>
  <div class="app">
    <header class="header">
      <h1>🎬 IronContacts</h1>
      <p>Manage your movie industry contacts</p>
    </header>

    <div class="buttons">
      <button
        @click="addRandomContact"
        :disabled="remainingContacts.length === 0"
      >
        ➕ Add Random Contact
      </button>

      <button @click="sortByName">
        Sort by Name
      </button>

      <button @click="sortByPopularity">
        Sort by Popularity
      </button>
    </div>

    <div class="table-container">
      <table>
        <thead>
          <tr>
            <th>Picture</th>
            <th>Name</th>
            <th>Popularity</th>
            <th>Won an Oscar</th>
            <th>Won an Emmy</th>
            <th>Action</th>
          </tr>
        </thead>

        <tbody>
          <tr v-for="contact in contacts" :key="contact.id">
            <td>
              <img
                :src="contact.pictureUrl"
                :alt="contact.name"
                class="contact-image"
              />
            </td>

            <td>{{ contact.name }}</td>
            <td>{{ contact.popularity.toFixed(2) }}</td>

            <td>{{ contact.wonOscar ? "🏆" : "" }}</td>
            <td>{{ contact.wonEmmy ? "🏆" : "" }}</td>

            <td>
              <button
                class="delete-button"
                @click="deleteContact(contact.id)"
              >
                Delete
              </button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <p class="contact-count">
      Showing {{ contacts.length }} contacts
    </p>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";
import allContacts from "./contacts.json";

// Iteration 1: Display the first 5 contacts
const contacts = ref(allContacts.slice(0, 5));

// Find contacts that are not currently displayed
const remainingContacts = computed(() => {
  return allContacts.filter(
    (contact) =>
      !contacts.value.some(
        (existingContact) => existingContact.id === contact.id
      )
  );
});

// Iteration 3: Add a random contact
const addRandomContact = () => {
  if (remainingContacts.value.length === 0) return;

  const randomIndex = Math.floor(
    Math.random() * remainingContacts.value.length
  );

  const randomContact = remainingContacts.value[randomIndex];

  contacts.value.push(randomContact);
};

// Iteration 4: Sort alphabetically
const sortByName = () => {
  contacts.value = [...contacts.value].sort((a, b) =>
    a.name.localeCompare(b.name)
  );
};

// Iteration 4: Sort by popularity (highest first)
const sortByPopularity = () => {
  contacts.value = [...contacts.value].sort(
    (a, b) => b.popularity - a.popularity
  );
};

// Iteration 5: Delete a contact
const deleteContact = (id) => {
  contacts.value = contacts.value.filter(
    (contact) => contact.id !== id
  );
};
</script>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  background: #f3f5f9;
  color: #333;
}

.app {
  max-width: 1150px;
  margin: 40px auto;
  padding: 30px;
}

.header {
  text-align: center;
  margin-bottom: 30px;
}

.header h1 {
  font-size: 36px;
  color: #1d3557;
  margin-bottom: 8px;
}

.header p {
  color: #777;
}

.buttons {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 30px;
}

button {
  border: none;
  padding: 12px 20px;
  border-radius: 6px;
  background: #2878c8;
  color: white;
  font-size: 14px;
  cursor: pointer;
  transition: 0.2s;
}

button:hover {
  background: #185b9c;
}

button:disabled {
  background: #aaa;
  cursor: not-allowed;
}

.table-container {
  overflow-x: auto;
  background: white;
  border-radius: 10px;
  box-shadow: 0 3px 12px rgba(0, 0, 0, 0.08);
}

table {
  width: 100%;
  border-collapse: collapse;
  text-align: center;
}

th {
  background: #1d3557;
  color: white;
  padding: 16px 12px;
}

td {
  padding: 14px 12px;
  border-bottom: 1px solid #eee;
}

tbody tr:hover {
  background: #f0f6ff;
}

.contact-image {
  width: 65px;
  height: 65px;
  border-radius: 50%;
  object-fit: cover;
}

.delete-button {
  background: #dc3545;
  padding: 9px 14px;
}

.delete-button:hover {
  background: #a71d2a;
}

.contact-count {
  text-align: center;
  color: #777;
  margin-top: 20px;
}
</style>
