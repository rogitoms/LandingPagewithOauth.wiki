### **Authentication Flow in Nuxt 3**
This document explains how authentication works in this Nuxt 3 project, including OAuth token exchange, session management, and route protection.

---

## **1. Authentication Overview**
The application uses an **OAuth 2.0 flow** to authenticate users. The process includes:
1. Redirecting users to an **OAuth provider**.
2. Receiving an **authorization code** from the provider.
3. Exchanging the code for an **access token**.
4. Storing the token in **Pinia (Vue state management)**.
5. Protecting routes to ensure only authenticated users can access specific pages.

---

## **2. OAuth Authentication Flow**
### **Step 1: Redirecting Users to OAuth Provider**
When a user initiates login, they are redirected to the OAuth provider with a **state parameter** to track the session.

```vue
<!-- Index.vue -->
<template>
  <button @click="login" class="btn">
    Sign in
  </button>
</template>

<script setup>
  const login = async () => {
  try {
    const response = await axios.get('/api/auth/login');
    const { authUrl } = response.data;
    window.location.href = authUrl;
  } catch (error) {
    console.error('Error during login:', error);
  }
};;
</script>
```

---

### **Step 2: OAuth Provider Redirects Back with Code**
After a successful login, the OAuth provider redirects the user back to our Nuxt app at `/auth/redirect`, including an `authorization code` in the URL.

Example:
```
https://example.com/auth/redirect?code=AUTH_CODE&state=dashboard
```

---

### **Step 3: Exchanging the Code for an Access Token**
Nuxt fetches the **access token** from the backend API:

```vue
<!-- redirect.vue -->
<script setup>
import { useAuthStore } from '~/stores/auth';
import { useRoute, useRouter } from 'vue-router';
import { $fetch } from 'ofetch';

const loading = ref(true);
const error = ref(null);
const route = useRoute();
const router = useRouter();

const mounted = async () => {
  console.log('Route query:', route.query);

  const params = new URLSearchParams(route.query);
  const code = params.get('code');
  const state = params.get('state');

  if (!state) {
    error.value = 'Invalid request: Missing state parameter.';
    loading.value = false;
    return;
  }

  if (!code) {
    error.value = 'Missing authorization code.';
    loading.value = false;
    return;
  }

  try {
    const response = await $fetch('/api/auth/exchange-code', {
      method: 'GET',
      params: { code, state },
      credentials: 'include',
    });

    const { accessToken } = response;

    if (!accessToken) {
      error.value = 'Authentication failed. No access token returned.';
      loading.value = false;
      return;
    }

    const authStore = useAuthStore();
    authStore.setAccessToken(accessToken); // Store token in Pinia

    console.log('Authentication successful:', accessToken);

    // Redirect to dashboard (middleware will allow access)
    router.push('/dashboard');
  } catch (err) {
    console.error('Error during OAuth exchange:', err.response?.data || err.message);
    error.value = 'Authentication failed. Please try again.';
  } finally {
    loading.value = false;
  }
};

mounted();
</script>
```

---

## 🔐 **3. Storing the Authentication Token**
The **access token** is stored using **Pinia**, a Vue state management library.

```javascript
// stores/auth.js
import { defineStore } from 'pinia';//pini store
import { ref } from 'vue';
import { useCookie } from '#app';

export const useAuthStore = defineStore('auth', () => {
  const user = ref(null);//store user data
  const accessToken = useCookie('accessToken'); // Use cookies instead of localStorage to store accesstoken

  //update user data
  function setUser(userData) {
    user.value = userData;
  }

  //store access token
  function setAccessToken(newToken) {
    if (!newToken) {//check if token is valid
      console.error("Attempted to store an empty access token!");
      return;
    }
    accessToken.value = newToken; // Store token in the cookie
    console.log("Token Stored:", newToken);
  }

  //clear user data
  function logout() {
    user.value = null;
    accessToken.value = null;
    accessToken.delete(); // Remove token from cookie no session remains
    console.log("Logged out. Token removed.");
  }

  return { user, accessToken, setUser, setAccessToken, logout };
}, {
  persist: true // store state to persist across reloads
});
```

---

## 🛑 **4. Protecting Routes**
To prevent unauthorized access to protected pages, we use **middleware**.

### **Step 1: Create an Auth Middleware**
```javascript
// middleware/auth.js
export default defineNuxtRouteMiddleware((to, from) => {
  const authStore = useAuthStore();

  if (!authStore.accessToken) {
    return navigateTo('/');
  }
});
```

### **Step 2: Apply Middleware to Protected Pages**
```javascript
// pages/dashboard.vue
<script setup>
definePageMeta({
  middleware: 'auth'
});
</script>
```

Now, users **cannot access `/dashboard` unless they are logged in**.

---

## 🔓 **5. Logout Functionality**
To **log out**, simply clear the access token from Pinia.

```dashboard.vue
<template>
  <button @click="logout">Logout</button>
</template>

<script setup>
import { useAuthStore } from '~/stores/auth';
import { useRouter } from 'vue-router';

const authStore = useAuthStore();
const router = useRouter();

// Logout function
const logout = async () => {
  try {
    // Call the logout endpoint
    const response = await fetch('/api/auth/logout', {
      method: 'POST',
    });

    // Check for success response
    if (response.ok) {
      // Clear the user data from store
      authStore.setUser(null);

      // Redirect to the homepage after successful logout
      // Prevent returning to the dashboard by replacing the history state
      router.replace('/');} else {
      console.error('Logout failed');
    }
  } catch (error) {
    console.error('Error logging out:', error);
  }
};
</script>
```

---

## ✅ **Final Authentication Flow**
1️⃣ **User clicks "Sign in "** → Redirected to OAuth provider.  
2️⃣ **User logs in on OAuth provider's page**.  
3️⃣ **Provider redirects back to `/auth/redirect` with an authorization code**.  
4️⃣ **Nuxt exchanges code for an access token**.  
5️⃣ **Access token is stored in Pinia**.  
6️⃣ **User is redirected to `/dashboard` **.  
7️⃣ **Protected pages check for authentication before rendering**.  
8️⃣ **Users can log out, which clears their access token and redirects them to `/`(index.vue)**.  

---

## **Troubleshooting**
### "Missing authorization code."
- Ensure the OAuth provider is configured correctly and returns a `code`.

### "Authentication failed. Please try again."
- Check your API request to `/api/auth/exchange-code` to ensure the token exchange is successful.

### "Redirect loop or stuck at login."
- Ensure the `accessToken` is stored correctly in Pinia before redirecting.

---

## **Next Steps**
- ✅ Add **refresh token** mechanism to maintain user sessions.  
- ✅ Store the token in **localStorage** for persistence after page refresh.  
- ✅ Implement **role-based authentication** to restrict access based on user roles.  

---

### **Contributing**
Feel free to submit issues or feature requests in the **Issues** section!

---

This guide ensures that **authentication is handled smoothly and securely** in your Nuxt 3 app. 🚀🔥