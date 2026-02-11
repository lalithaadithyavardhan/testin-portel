# Employee Portal — React Frontend

> Admin portal for managing Aditya University employees. Built with React and connects to the Node.js + Express + MongoDB backend.

---

## 📁 Project Structure

```
employee-portal/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Sidebar.js         ← Navigation sidebar
│   │   ├── EmployeeForm.js    ← Add/Edit drawer
│   │   ├── EmployeeDetail.js  ← View detail drawer
│   │   └── DeleteConfirm.js   ← Delete confirmation modal
│   ├── context/
│   │   └── EmployeeContext.js ← Global state + API calls
│   ├── pages/
│   │   ├── Dashboard.js       ← Stats overview
│   │   └── EmployeesPage.js   ← Main table with CRUD
│   ├── services/
│   │   └── api.js             ← Axios API service layer
│   ├── App.js
│   ├── index.js
│   └── index.css              ← Full design system
└── package.json
```

---

## ⚡ Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Set backend URL
cp .env.example .env
# Edit REACT_APP_API_URL if your backend is not on port 5000

# 3. Make sure your Node.js backend is running!
#    cd ../employee-backend && npm run dev

# 4. Start the React app
npm start
```

The app runs on **http://localhost:3000**

---

## 🎯 Features

| Feature | Description |
|---------|-------------|
| 📊 Dashboard | Stats overview — total, active, inactive, favourites, by category |
| 📋 Table View | Paginated employee list with avatar initials |
| 🔍 Search | Live search across name, email, department |
| 🏷️ Filters | Filter by category, active status, favourites |
| ➕ Add Employee | Slide-in drawer — creates auth + profile atomically |
| ✏️ Edit Employee | Slide-in drawer — partial update of all profile fields |
| 👁️ View Details | Full detail view with all fields |
| ⭐ Favourites | One-click toggle in table row |
| 🗑️ Delete | Confirmation modal before hard delete |
| 🔔 Toast Notifications | Success / error feedback on every action |
| 📱 Responsive | Mobile-friendly layout |

---

## 🔗 Backend Integration

This app expects the [Employee Directory API](../employee-backend/README.md) running at the URL in `.env`.

The API endpoints used:

| Action | Endpoint |
|--------|----------|
| List / filter | `GET /api/v1/employees` |
| Register (Add) | `POST /api/v1/employees/register` |
| Update | `PATCH /api/v1/employees/:id` |
| Delete (full) | `DELETE /api/v1/employees/:id/full` |
| Toggle Fav | `PATCH /api/v1/employees/:id/favorite` |
| Deactivate | `PATCH /api/v1/employees/:id/deactivate` |
| Enums | `GET /api/v1/employees/meta/enums` |

---

## 🏗️ Build for Production

```bash
npm run build
```

Generates a `build/` folder. Deploy to Vercel, Netlify, or any static host.

Set `REACT_APP_API_URL` to your production backend URL before building.
