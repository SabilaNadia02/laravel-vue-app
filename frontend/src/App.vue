<template>
  <div class="p-4">
    <h1>Vue + Laravel 11 + Sanctum Demo</h1>

    <div v-if="!token">
      <h2>Login</h2>
      <input v-model="email" placeholder="Email" />
      <input v-model="password" type="password" placeholder="Password" />
      <button @click="login">Login</button>

      <div v-if="error" style="color: red; margin-top: 10px;">
        {{ error }}
      </div>
    </div>

    <div v-else>
      <h2>Welcome, {{ user?.name }}!</h2>
      <button @click="getProfile">Get Profile</button>
      <p v-if="profile">Hello, {{ profile.name }} ({{ profile.email }})</p>
      <button @click="logout">Logout</button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import api from "./api";

const email = ref("");
const password = ref("");
const token = ref(localStorage.getItem("token") || "");
const user = ref(JSON.parse(localStorage.getItem("user") || "null"));
const profile = ref(null);
const error = ref("");

onMounted(() => {
  // Cek jika token masih valid
  if (token.value) {
    getProfile();
  }
});

const login = async () => {
  try {
    error.value = "";
    const res = await api.post("/login", {
      email: email.value,
      password: password.value,
    });

    token.value = res.data.token;
    user.value = res.data.user;

    localStorage.setItem("token", token.value);
    localStorage.setItem("user", JSON.stringify(user.value));

    // Reset form
    email.value = "";
    password.value = "";

  } catch (err) {
    error.value = err.response?.data?.message || "Login failed";
    console.error("Login error:", err);
  }
};

const getProfile = async () => {
  try {
    const res = await api.get("/profile");
    profile.value = res.data;
  } catch (err) {
    console.error("Profile error:", err);
    // Token mungkin expired, logout
    logout();
  }
};

const logout = async () => {
  try {
    await api.post("/logout");
  } catch (err) {
    console.error("Logout error:", err);
  } finally {
    token.value = "";
    user.value = null;
    profile.value = null;
    localStorage.removeItem("token");
    localStorage.removeItem("user");
  }
};
</script>