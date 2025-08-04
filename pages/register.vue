<template>
    <div class="d-flex align-items-center justify-content-center bg-light">
      <div class="card p-4 shadow-sm" style="width: 100%; max-width: 400px;">
        <h2 class="text-center mb-4">Register</h2>
  
        <form @submit.prevent="handleRegister">
          <div class="mb-3">
            <label for="name" class="form-label">Full Name</label>
            <input
              type="text"
              class="form-control"
              id="name"
              v-model="name"
              required
            />
          </div>
  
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
            <button type="submit" class="btn btn-success">Create Account</button>
          </div>
        </form>
  
        <div class="mt-3 text-center">
          <p class="mb-0">
            Already have an account?
            <NuxtLink to="/login" class="text-decoration-none">Login</NuxtLink>
          </p>
        </div>
      </div>
    </div>
  </template>
  
  <script setup>
  import { ref } from 'vue'
  import { useRouter } from 'vue-router'
  
  const name = ref('')
  const email = ref('')
  const password = ref('')
  const router = useRouter()
  
  const handleRegister = async () => {
    // Simulate registration logic (replace with real API call)
    if (name.value && email.value && password.value) {
      // Normally you'd call an API here
      alert(`Account created for ${name.value}`)
      router.push('/login')
    } else {
      alert('Please fill all fields.')
    }
  }
  </script>
  
  <style scoped>
  body {
    background-color: #f8f9fa;
  }
  </style>
  