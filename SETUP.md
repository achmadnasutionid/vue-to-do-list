# Setup Guide - Vue.js To-Do List

## 📋 Step-by-Step Setup Instructions

### Step 1: Install Dependencies

Open terminal in the `vue-to-do-list` folder and run:

```bash
cd D:\vue-to-do-list
npm install
```

This will install:
- Vue 3
- Vite (build tool)
- Axios (HTTP client - currently using Fetch API)

### Step 2: Update Go Backend CORS (Important!)

Your Go backend needs to allow requests from the Vue frontend (port 3000).

**Option A: Update CORS for Vue only (Recommended for development)**

Update `D:\to-do-list\main.go` to change CORS from:
```go
w.Header().Set("Access-Control-Allow-Origin", "http://localhost:8080")
```

To:
```go
w.Header().Set("Access-Control-Allow-Origin", "http://localhost:3000")
```

You'll need to change this in all handler functions:
- `getTodos`
- `addTodo`
- `completeTodo`
- `deleteTodo`
- `login`
- `logout`
- `getCurrentUser`
- `createUser`
- `getUsers`
- `updatePassword`
- `updateUser`
- `deleteUser`
- `handleOptions`

**Option B: Allow both origins (for testing both versions)**

You can create a helper function to check the origin:

```go
func setCORSHeaders(w http.ResponseWriter, origin string) {
    allowedOrigins := []string{"http://localhost:8080", "http://localhost:3000"}
    for _, allowed := range allowedOrigins {
        if origin == allowed {
            w.Header().Set("Access-Control-Allow-Origin", origin)
            break
        }
    }
    w.Header().Set("Access-Control-Allow-Credentials", "true")
}
```

### Step 3: Start the Go Backend

Open **Terminal 1**:

```bash
cd D:\to-do-list
go run main.go
```

You should see:
```
🚀 Team To-Do App Server Starting...
📍 Server: http://localhost:8080
```

### Step 4: Start the Vue Frontend

Open **Terminal 2** (new terminal):

```bash
cd D:\vue-to-do-list
npm run dev
```

You should see:
```
  VITE v5.x.x  ready in xxx ms

  ➜  Local:   http://localhost:3000/
  ➜  Network: use --host to expose
```

### Step 5: Access the Application

1. Open browser: http://localhost:3000
2. You should see the login page
3. Use demo credentials:
   - **Admin**: username=`admin`, password=`admin`
   - **User**: username=`alice`, password=`password123`

## 🎯 What's Created

Your Vue.js project structure:

```
vue-to-do-list/
├── src/
│   ├── components/
│   │   ├── LoginForm.vue       ✅ Login component
│   │   ├── Dashboard.vue        ✅ Main dashboard
│   │   ├── Header.vue           ✅ Header with logout
│   │   ├── TodoManagement.vue  ✅ Full todo management
│   │   ├── UserManagement.vue ✅ Admin user management
│   │   └── PasswordUpdate.vue  ✅ User password update
│   ├── config/
│   │   └── api.js              ✅ API configuration
│   ├── App.vue                 ✅ Root component
│   ├── main.js                 ✅ Entry point
│   └── style.css               ✅ Global styles
├── index.html                  ✅ HTML entry
├── package.json                ✅ Dependencies
├── vite.config.js              ✅ Vite config
└── README.md                   ✅ Documentation
```

## 🔧 Troubleshooting

### Issue: CORS Error
**Error**: `Access to fetch at 'http://localhost:8080/...' has been blocked by CORS policy`

**Solution**: Make sure you updated CORS headers in `main.go` to allow `http://localhost:3000`

### Issue: npm install fails
**Solution**: Make sure you have Node.js installed:
```bash
node --version  # Should be v18 or higher
npm --version
```

### Issue: Backend not responding
**Solution**: Make sure Go backend is running on port 8080 before starting Vue dev server

### Issue: Port 3000 already in use
**Solution**: Vite will automatically use the next available port (3001, 3002, etc.)

## 🚀 Next Steps

Once everything is running:

1. ✅ Test login with demo credentials
2. ✅ Create todos as admin
3. ✅ Test user filtering
4. ✅ Test pagination
5. ✅ Try user management (admin only)
6. ✅ Test password update (general users)

## 📝 Development Tips

- Vue dev server has **Hot Module Replacement (HMR)** - changes auto-reload!
- Use browser DevTools to see API requests
- Check Network tab for CORS issues
- Vue components are reactive - data updates automatically!

## 🎉 You're Ready!

Both servers should be running:
- ✅ Go backend on http://localhost:8080
- ✅ Vue frontend on http://localhost:3000

Enjoy your Vue.js + Go application! 🚀
