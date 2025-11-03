# 🎯 Vue.js Backend Integration Guide

## 🔑 Critical Vue.js Points for Backend Integration

### 1. **Credentials: 'include' - CRITICAL for Cookies!**

**What to say:**
- "You **MUST** use `credentials: 'include'` in fetch requests to send cookies"
- "Without this, session cookies won't be sent, and authentication will fail"
- "This is required because of CORS - cookies are only sent with credentials flag"

**Why it's critical:**
```javascript
// ❌ WRONG - Cookies won't be sent
fetch('http://localhost:8080/login', {
    method: 'POST',
    body: JSON.stringify({ username, password })
})

// ✅ CORRECT - Cookies are sent
fetch('http://localhost:8080/login', {
    method: 'POST',
    credentials: 'include',  // ← CRITICAL!
    body: JSON.stringify({ username, password })
})
```

**Real-world impact:**
- Without `credentials: 'include'`: Login works, but subsequent requests fail (no session cookie)
- With `credentials: 'include'`: Full authentication flow works

---

### 2. **API Base URL Configuration**

**What to say:**
- "Use **environment variables** for API base URL"
- "Different URLs for development, staging, and production"
- "Vite uses `import.meta.env` for environment variables"

**Implementation:**
```javascript
// src/config/api.js
export const API_BASE = import.meta.env.VITE_API_BASE || 'http://localhost:8080'

// .env.development
VITE_API_BASE=http://localhost:8080

// .env.production
VITE_API_BASE=https://api.myapp.com
```

**Benefits:**
- ✅ No hardcoded URLs
- ✅ Easy to switch environments
- ✅ Build-time configuration (Vite replaces variables)

---

### 3. **Centralized API Request Helper**

**What to say:**
- "Create a **centralized API helper** to avoid repeating fetch configuration"
- "Consistent error handling across all API calls"
- "Single place to add headers, authentication tokens, etc."

**Implementation:**
```javascript
// src/config/api.js
export const API_BASE = 'http://localhost:8080'

export const apiRequest = async (url, options = {}) => {
  const defaultOptions = {
    credentials: 'include',  // Always include credentials
    headers: {
      'Content-Type': 'application/json',
      ...options.headers
    },
    ...options
  }

  const response = await fetch(`${API_BASE}${url}`, defaultOptions)
  
  if (!response.ok) {
    const error = await response.json().catch(() => ({ error: 'Request failed' }))
    throw new Error(error.error || 'Request failed')
  }

  return response.json()
}

// Usage in components
import { apiRequest } from '../config/api.js'

// Instead of:
fetch('http://localhost:8080/todos', { credentials: 'include', ... })

// Use:
const todos = await apiRequest('/todos')
```

**Benefits:**
- ✅ DRY (Don't Repeat Yourself)
- ✅ Consistent error handling
- ✅ Easy to add interceptors later (request/response)
- ✅ Single place to update headers

---

### 4. **Reactive State Management**

**What to say:**
- "Use Vue's **reactive state** (`ref`, `reactive`) to store API responses"
- "When state changes, Vue **automatically updates the UI**"
- "No manual DOM manipulation needed"

**Implementation:**
```javascript
import { ref } from 'vue'

export default {
  setup() {
    // Reactive state
    const todos = ref([])
    const loading = ref(false)
    const error = ref(null)

    // Load data - state updates automatically update UI
    async function loadTodos() {
      loading.value = true
      error.value = null
      
      try {
        todos.value = await apiRequest('/todos')  // ← Auto-updates UI!
      } catch (err) {
        error.value = err.message
      } finally {
        loading.value = false
      }
    }

    // Component lifecycle - load data when mounted
    onMounted(() => {
      loadTodos()
    })

    return {
      todos,      // Reactive - UI updates when changed
      loading,    // Reactive - shows loading state
      error,      // Reactive - shows error message
      loadTodos
    }
  }
}
```

**Template:**
```vue
<template>
  <div v-if="loading">Loading...</div>
  <div v-else-if="error">{{ error }}</div>
  <div v-else>
    <div v-for="todo in todos" :key="todo.id">
      {{ todo.text }}
    </div>
  </div>
</template>
```

**Key Point:**
- When `todos.value` changes, Vue automatically re-renders the template
- No `innerHTML` manipulation needed like vanilla JavaScript!

---

### 5. **Component Lifecycle for API Calls**

**What to say:**
- "Use **`onMounted`** hook to load data when component loads"
- "Don't fetch data in `setup()` directly - use lifecycle hooks"
- "Use `onUnmounted` to clean up (cancel requests, clear timers)"

**Implementation:**
```javascript
import { ref, onMounted, onUnmounted } from 'vue'

export default {
  setup() {
    const todos = ref([])
    let abortController = null

    async function loadTodos() {
      // Cancel previous request if still pending
      if (abortController) {
        abortController.abort()
      }

      abortController = new AbortController()
      
      try {
        const response = await fetch('/api/todos', {
          credentials: 'include',
          signal: abortController.signal  // For cancellation
        })
        todos.value = await response.json()
      } catch (error) {
        if (error.name !== 'AbortError') {
          console.error('Failed to load todos:', error)
        }
      }
    }

    // Load data when component is mounted
    onMounted(() => {
      loadTodos()
    })

    // Clean up when component is unmounted
    onUnmounted(() => {
      if (abortController) {
        abortController.abort()
      }
    })

    return { todos, loadTodos }
  }
}
```

**Why this matters:**
- ✅ Prevents memory leaks
- ✅ Avoids race conditions
- ✅ Best practice for async operations

---

### 6. **Error Handling Pattern**

**What to say:**
- "Always use **try-catch** blocks for async operations"
- "Handle different error types: network errors, API errors, validation errors"
- "Show user-friendly error messages"

**Implementation:**
```javascript
async function createUser(userData) {
  const usernameError = ref('')
  const passwordError = ref('')

  try {
    const response = await fetch('/api/users', {
      method: 'POST',
      credentials: 'include',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(userData)
    })

    if (!response.ok) {
      // Handle different status codes
      if (response.status === 400) {
        const error = await response.json()
        // Field-specific errors
        if (error.field === 'username') {
          usernameError.value = error.message
        } else if (error.field === 'password') {
          passwordError.value = error.message
        }
      } else if (response.status === 401) {
        // Redirect to login
        router.push('/login')
      } else if (response.status === 403) {
        // Show forbidden message
        showError('You do not have permission to perform this action')
      }
      return
    }

    const user = await response.json()
    showSuccess('User created successfully!')
    return user

  } catch (error) {
    // Network errors
    if (error.name === 'TypeError') {
      showError('Network error. Please check your connection.')
    } else {
      showError(error.message || 'An error occurred')
    }
  }
}
```

**Error Types to Handle:**
- ✅ **Network Errors**: No connection, timeout
- ✅ **API Errors**: 400, 401, 403, 404, 500
- ✅ **Validation Errors**: Field-specific messages
- ✅ **JSON Parse Errors**: Invalid response format

---

### 7. **Loading States**

**What to say:**
- "Always show **loading indicators** during API calls"
- "Prevent duplicate requests with loading flags"
- "Disable buttons during loading to prevent double submission"

**Implementation:**
```javascript
const loading = ref(false)

async function submitForm() {
  if (loading.value) return  // Prevent duplicate requests
  
  loading.value = true
  
  try {
    await apiRequest('/api/todos', {
      method: 'POST',
      body: JSON.stringify(formData)
    })
    // Success
  } catch (error) {
    // Error handling
  } finally {
    loading.value = false
  }
}
```

**Template:**
```vue
<template>
  <button @click="submitForm" :disabled="loading">
    {{ loading ? 'Submitting...' : 'Submit' }}
  </button>
  
  <div v-if="loading" class="spinner">Loading...</div>
</template>
```

**Benefits:**
- ✅ Better UX - users know something is happening
- ✅ Prevents accidental double submissions
- ✅ Shows progress feedback

---

### 8. **Session Management from Vue Side**

**What to say:**
- "Check session status on app load using `/me` endpoint"
- "Store user data in reactive state"
- "Handle session expiration gracefully"

**Implementation:**
```javascript
// App.vue
import { ref, onMounted } from 'vue'
import { apiRequest } from './config/api.js'

export default {
  setup() {
    const currentUser = ref(null)
    const checkingSession = ref(true)

    // Check if user is logged in
    async function checkSession() {
      try {
        const user = await apiRequest('/me')
        currentUser.value = user
      } catch (error) {
        // Not logged in or session expired
        currentUser.value = null
      } finally {
        checkingSession.value = false
      }
    }

    onMounted(() => {
      checkSession()
    })

    // Login handler
    function handleLogin(user) {
      currentUser.value = user
    }

    // Logout handler
    async function handleLogout() {
      try {
        await apiRequest('/logout', { method: 'POST' })
      } catch (error) {
        // Continue with logout even if API call fails
      } finally {
        currentUser.value = null
      }
    }

    return {
      currentUser,
      checkingSession,
      handleLogin,
      handleLogout
    }
  }
}
```

**Template:**
```vue
<template>
  <div v-if="checkingSession">Checking session...</div>
  <div v-else-if="currentUser">
    <!-- Dashboard -->
  </div>
  <div v-else>
    <!-- Login Form -->
  </div>
</template>
```

---

### 9. **CORS Configuration in Vue**

**What to say:**
- "CORS is configured on the **backend** (Go), not in Vue.js"
- "Vue.js just needs to include credentials in requests"
- "If you get CORS errors, fix them on the backend"

**Common CORS Error:**
```
Access to fetch at 'http://localhost:8080/login' from origin 'http://localhost:3000' 
has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present.
```

**Solution:**
- ❌ Don't try to fix it in Vue.js
- ✅ Fix it in Go backend - add origin to CORS whitelist

**Vue.js side (just ensure credentials):**
```javascript
// This is all Vue.js needs to do
fetch('http://localhost:8080/api', {
  credentials: 'include'  // ← This is required
})
```

---

### 10. **Content-Type Header**

**What to say:**
- "Always set `Content-Type: application/json` for POST/PUT requests"
- "Required for backend to parse JSON body correctly"
- "Not needed for GET requests"

**Implementation:**
```javascript
// ✅ CORRECT - POST with JSON
await fetch('/api/todos', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'  // ← Required!
  },
  credentials: 'include',
  body: JSON.stringify({ text: 'New todo' })
})

// ✅ CORRECT - GET (no Content-Type needed)
await fetch('/api/todos', {
  credentials: 'include'
})

// ❌ WRONG - POST without Content-Type
await fetch('/api/todos', {
  method: 'POST',
  body: JSON.stringify({ text: 'New todo' })  // Backend might not parse this!
})
```

---

### 11. **Request/Response Interceptors (Advanced)**

**What to say:**
- "Use interceptors to handle common concerns globally"
- "Add authentication tokens, log requests, handle errors consistently"
- "Can be implemented with a wrapper function"

**Implementation:**
```javascript
// src/utils/apiInterceptor.js
import { API_BASE } from '../config/api.js'

export async function apiRequest(url, options = {}) {
  // Request interceptor - add common headers
  const requestOptions = {
    credentials: 'include',
    headers: {
      'Content-Type': 'application/json',
      ...options.headers
    },
    ...options
  }

  try {
    const response = await fetch(`${API_BASE}${url}`, requestOptions)

    // Response interceptor - handle errors
    if (!response.ok) {
      if (response.status === 401) {
        // Auto-redirect to login on unauthorized
        window.location.href = '/login'
        throw new Error('Unauthorized')
      }

      const error = await response.json().catch(() => ({ 
        error: `HTTP ${response.status}` 
      }))
      throw new Error(error.error || 'Request failed')
    }

    // Parse JSON response
    const contentType = response.headers.get('content-type')
    if (contentType && contentType.includes('application/json')) {
      return await response.json()
    }

    return response
  } catch (error) {
    // Global error handling
    console.error('API Request failed:', error)
    throw error
  }
}
```

**Benefits:**
- ✅ Centralized error handling
- ✅ Auto-redirect on 401
- ✅ Consistent request/response format
- ✅ Easy to add logging, analytics, etc.

---

### 12. **Environment Variables in Vite**

**What to say:**
- "Vite uses `import.meta.env` for environment variables"
- "Variables must start with `VITE_` to be exposed to frontend"
- "Different files for different environments"

**Setup:**
```javascript
// .env.development
VITE_API_BASE=http://localhost:8080
VITE_APP_NAME=To-Do App (Dev)

// .env.production
VITE_API_BASE=https://api.myapp.com
VITE_APP_NAME=To-Do App

// src/config/api.js
export const API_BASE = import.meta.env.VITE_API_BASE || 'http://localhost:8080'
export const APP_NAME = import.meta.env.VITE_APP_NAME || 'To-Do App'
```

**Important:**
- ⚠️ Variables without `VITE_` prefix are **not exposed** to frontend
- ⚠️ Never expose sensitive data (API keys, secrets) - backend only!
- ⚠️ Values are replaced at **build time**, not runtime

---

### 13. **Computed Properties for Filtered/Sorted Data**

**What to say:**
- "Use **computed properties** for derived data (filtered, sorted)"
- "Computed properties are **cached** - only recompute when dependencies change"
- "Better performance than methods"

**Implementation:**
```javascript
import { ref, computed } from 'vue'

export default {
  setup() {
    const todos = ref([])
    const currentFilter = ref('all')
    const userFilter = ref('')

    // Computed - only recalculates when todos or filters change
    const filteredTodos = computed(() => {
      let result = todos.value

      // Filter by status
      if (currentFilter.value === 'pending') {
        result = result.filter(t => !t.completed)
      } else if (currentFilter.value === 'completed') {
        result = result.filter(t => t.completed)
      }

      // Filter by user
      if (userFilter.value) {
        result = result.filter(t => t.user === userFilter.value)
      }

      return result
    })

    // Computed for pagination
    const itemsPerPage = 10
    const currentPage = ref(1)
    const paginatedTodos = computed(() => {
      const start = (currentPage.value - 1) * itemsPerPage
      return filteredTodos.value.slice(start, start + itemsPerPage)
    })

    return {
      todos,
      filteredTodos,    // ← Cached, auto-updates
      paginatedTodos    // ← Cached, auto-updates
    }
  }
}
```

**Benefits:**
- ✅ Automatic caching
- ✅ Only recalculates when needed
- ✅ Better performance than methods

---

### 14. **TypeScript (Optional but Recommended)**

**What to say:**
- "Use **TypeScript** for type safety"
- "Define interfaces for API responses"
- "Catches errors at compile time"

**Implementation:**
```typescript
// types/api.ts
export interface Todo {
  id: number
  text: string
  completed: boolean
  user: string
  created_at: string
}

export interface User {
  id: number
  username: string
  role: 'admin' | 'user'
}

// api.ts
import type { Todo, User } from './types/api'

export async function getTodos(): Promise<Todo[]> {
  const response = await fetch('/api/todos', { credentials: 'include' })
  return response.json()
}
```

**Benefits:**
- ✅ Type safety
- ✅ Better IDE autocomplete
- ✅ Catches errors before runtime

---

## 🎤 Interview Answers - Vue.js Side

### Q: "What are the key considerations when integrating Vue.js with a backend API?"

**Answer:**
"Several critical points: First, **`credentials: 'include'`** is mandatory for cookie-based authentication - without it, session cookies won't be sent. Second, use **environment variables** for API base URLs to support different environments. Third, create a **centralized API helper** function to avoid repeating fetch configuration and ensure consistent error handling. Fourth, use Vue's **reactive state** (`ref`, `reactive`) to store API responses, which automatically updates the UI when data changes. Fifth, handle component **lifecycle properly** - use `onMounted` for loading data and `onUnmounted` for cleanup. Sixth, always implement **loading states** and **error handling** with try-catch blocks. Finally, set proper **Content-Type headers** for JSON requests."

### Q: "How do you handle authentication in Vue.js when working with a backend?"

**Answer:**
"We use **cookie-based sessions** managed by the backend. On app initialization, we call the `/me` endpoint to check if a session exists. If valid, we store the user data in reactive state. For all API requests, we include `credentials: 'include'` to automatically send cookies. When the user logs in, we store the returned user object in component state. On logout, we call the backend logout endpoint and clear local state. We handle session expiration by checking for 401 responses and redirecting to login. The session is stored in encrypted cookies by the backend, not in Vue.js local storage."

### Q: "How do you handle errors from the backend in Vue.js?"

**Answer:**
"We implement a **multi-layered error handling strategy**. First, we use a centralized API helper that checks `response.ok` and throws errors for non-2xx responses. Second, we differentiate between error types - network errors (TypeError), API errors (400, 401, 403, 404, 500), and validation errors. Third, we parse error responses as JSON to extract error messages. Fourth, we display user-friendly error messages in the UI. For field-specific validation errors, we show them inline under the related input fields. For authentication errors (401), we redirect to login. For permission errors (403), we show a forbidden message. All errors are caught in try-catch blocks and handled gracefully."

---

## 📝 Critical Checklist

### Before Starting Integration:
- ✅ API base URL configured via environment variables
- ✅ Backend CORS configured to allow your Vue.js origin
- ✅ Centralized API helper function created
- ✅ Error handling strategy defined

### In Every API Call:
- ✅ `credentials: 'include'` for cookie-based auth
- ✅ `Content-Type: application/json` for POST/PUT
- ✅ Try-catch block for error handling
- ✅ Loading state management

### After Integration:
- ✅ Session check on app load (`/me` endpoint)
- ✅ Reactive state for API responses
- ✅ Computed properties for derived data
- ✅ Lifecycle hooks for data loading and cleanup
- ✅ User-friendly error messages

---

## 🚀 Best Practices Summary

1. **Always use `credentials: 'include'`** - Critical for cookies!
2. **Centralize API calls** - Use helper functions
3. **Use reactive state** - Let Vue handle UI updates
4. **Handle errors gracefully** - User-friendly messages
5. **Show loading states** - Better UX
6. **Environment variables** - Different configs for dev/prod
7. **Lifecycle hooks** - Load data on mount, cleanup on unmount
8. **Computed properties** - For filtered/sorted data
9. **Content-Type headers** - For JSON requests
10. **TypeScript** - For type safety (optional but recommended)

Good luck! 🎉
