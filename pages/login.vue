<template>
    <div class="d-flex align-items-center justify-content-center bg-light">
      <div class="card p-4 shadow-sm" style="width: 100%; max-width: 400px;">
        <h2 class="text-center mb-4">Login</h2>
  
        <form @submit.prevent="handleLogin">
          <div class="mb-3">
            <label for="email" class="form-label">Email address</label>
            <input
              type="email"
              class="form-control"
              id="email"
              v-model="email"
              required
            />
          </div>
  
          <div class="mb-3">
            <label for="password" class="form-label">Password</label>
            <input
              type="password"
              class="form-control"
              id="password"
              v-model="password"
              required
            />
          </div>
  
          <div class="d-grid">
            <button type="submit" class="btn btn-primary">Login</button>
          </div>
        </form>
  
        <div class="mt-3 text-center">
          <p class="mb-0">
            Don't have an account?
            <NuxtLink to="/register" class="text-decoration-none">Register</NuxtLink>
          </p>
        </div>
      </div>
    </div>
  </template>
  
  <script setup>
  import { ref } from 'vue'
  import { useRouter } from 'vue-router'
  
  const email = ref('')
  const password = ref('')
  const router = useRouter()
  
  const handleLogin = async () => {
    // Simulate login logic (replace with real API call)
    if (email.value === 'test@example.com' && password.value === 'password') {
      // Navigate to dashboard/home
      router.push('/dashboard')
    } else {
      alert('Invalid credentials')
    }
  }
  </script>
  
  <style scoped>
  body {
    background-color: #f8f9fa;
  }
  </style>
  