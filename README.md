# Full-Stack Todo App

This repository contains a full-stack Todo application built with:

- Backend: `Node.js`, `Express`, `MongoDB`, `Mongoose`, `dotenv`, `cors`, `morgan`
- Frontend: `React`, `Vite`
- Database: MongoDB (compatible with MongoDB Compass)

## Project structure

- `backend/` - Express API, MongoDB connection, task routes, controllers, models
- `frontend/node/` - React application built with Vite

## Features

- Create, read, update, delete tasks
- Persist tasks to MongoDB
- Toggle task completion
- Simple API error handling and middleware
- Local development proxy from Vite to Express

## Prerequisites

- Node.js 18+ installed
- MongoDB Atlas / local MongoDB instance
- MongoDB Compass (optional, for visual DB management)

## Setup

### 1. Configure environment variables

Create a `.env` file inside `backend/` with the following values:

```env
PORT=3000
MONGODB_URI=your-mongodb-connection-string
CORS_ORIGIN=http://localhost:5173
```

Example MongoDB Atlas connection string:

```env
MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/todoapp?retryWrites=true&w=majority
```

If you use MongoDB Compass, connect with the same connection string and verify the `todoapp` database is reachable.

### 2. Install dependencies

From the repository root:

```bash
cd backend
npm install

cd ../frontend/node
npm install
```

### 3. Start the backend

```bash
cd backend
npm start
```

The backend listens on `http://localhost:3000` by default.

### 4. Start the frontend

```bash
cd frontend/node
npm run dev
```

The frontend runs on `http://localhost:5173` and proxies `/api` requests to the backend.

## Application usage

- Open the React app in the browser
- Add a task using the form
- Mark tasks complete by clicking the toggle button
- Delete tasks using the delete button
- Task state is stored in MongoDB

## Notes for MongoDB Compass

- Open MongoDB Compass
- Use your `MONGODB_URI` connection string
- Connect to the database and inspect `tasks` collection
- The collection is created automatically when the first task is saved

## Recommended workflow

- Run the backend first
- Then run the frontend
- Use the browser dev tools and network panel to verify API calls
- Use Compass to monitor the `tasks` collection in real time

## Project conventions

- Backend uses ES modules (`type: module`)
- Express middleware handles JSON parsing, CORS, and logging
- Frontend uses React hooks with `fetch` for API calls
- Vite dev server proxies `/api` requests to `http://localhost:3000`

## Troubleshooting

- If the backend cannot connect to MongoDB, verify `MONGODB_URI` and network access
- If the frontend cannot reach the API, ensure the backend is running and Vite proxy is active
- If CORS issues appear, confirm `CORS_ORIGIN` is set to `http://localhost:5173`
"# webscanvas" 
