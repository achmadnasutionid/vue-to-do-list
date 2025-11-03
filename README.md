# Vue.js Frontend for Team To-Do List App

Vue.js frontend application for the Team To-Do List backend built with Go.

## 🚀 Quick Start

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- Go backend running on `http://localhost:8080`

### Installation

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the development server:**
   ```bash
   npm run dev
   ```

3. **Access the application:**
   - Frontend: http://localhost:3000
   - Make sure your Go backend is running on http://localhost:8080

### Build for Production

```bash
npm run build
```

The built files will be in the `dist/` folder.

## 📁 Project Structure

```
vue-to-do-list/
├── src/
│   ├── components/          # Vue components
│   │   ├── LoginForm.vue
│   │   ├── Dashboard.vue
│   │   ├── Header.vue
│   │   ├── TodoManagement.vue
│   │   ├── UserManagement.vue
│   │   └── PasswordUpdate.vue
│   ├── config/
│   │   └── api.js          # API configuration
│   ├── App.vue             # Root component
│   ├── main.js             # Entry point
│   └── style.css           # Global styles
├── index.html              # HTML entry point
├── package.json            # Dependencies
├── vite.config.js          # Vite configuration
└── README.md
```

## 🔌 Backend Connection

The frontend connects to the Go backend API running on `http://localhost:8080`.

Make sure your Go backend (`main.go`) has CORS configured to allow requests from `http://localhost:3000`:

```go
w.Header().Set("Access-Control-Allow-Origin", "http://localhost:3000")
```

## 📦 Features

- ✅ Login/Logout functionality
- ✅ Todo management (Create, Read, Complete, Delete)
- ✅ User management (Admin only)
- ✅ Password update (General users)
- ✅ Filtering (by status and user)
- ✅ Pagination
- ✅ Real-time updates
- ✅ Form validation
- ✅ Responsive design

## 🛠️ Development

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

### Technology Stack

- **Vue 3** - Progressive JavaScript framework
- **Vite** - Next generation frontend tooling
- **Axios** - HTTP client (optional, using Fetch API currently)

## 📝 Notes

- The frontend uses Vue 3 Composition API
- API requests use Fetch API with credentials included for session management
- All components are reactive and update automatically when data changes

## 🤝 Working with Backend

This Vue.js frontend is designed to work with the Go backend in the `to-do-list` folder.

To run both:

1. **Terminal 1 - Backend:**
   ```bash
   cd ../to-do-list
   go run main.go
   ```

2. **Terminal 2 - Frontend:**
   ```bash
   cd vue-to-do-list
   npm run dev
   ```

Both servers need to be running simultaneously!
