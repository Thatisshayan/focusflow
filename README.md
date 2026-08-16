# FocusFlow

A calm, focused task management application built with a React/Vite frontend and Node.js/Express backend with SQLite database.

## Features

- **Real Database**: Tasks persist in SQLite database (`backend/focusflow.db`)
- **True Full-Stack**: React frontend making API calls to Express backend
- **Low Friction UI**: Land directly into a "Today" view that answers "What do I do right now?"
- **Calm Design**: Soft borders, generous spacing, gentle colors. Overdue tasks use calm amber tones
- **Focus Mode**: Clicking "Focus" blurs the rest of the app away, showing only the task, timer, and options
- **"I'm Stuck" Flow**: Non-judgmental modal offering escape routes or ways to shrink tasks when overwhelmed

## Project Structure

```
focusflow/
├── backend/
│   ├── package.json
│   ├── server.js
│   └── database.js
└── frontend/
    ├── package.json
    ├── vite.config.js
    ├── index.html
    ├── tailwind.config.js
    ├── postcss.config.js
    └── src/
        ├── main.jsx
        ├── index.css
        └── App.jsx
```

## Setup Instructions

### 1. Backend Setup

```bash
# Navigate to backend directory
cd focusflow/backend

# Install dependencies
npm install

# Start the server
node server.js
```

You should see: "Backend running on http://localhost:3001"

### 2. Frontend Setup

```bash
# Navigate to frontend directory
cd focusflow/frontend

# Install dependencies
npm install

# Start the development server
npm run dev
```

You should see a Vite output with a local URL, usually `http://localhost:5173`

### 3. Using the Application

1. Make sure both backend and frontend are running
2. Open your browser to the frontend URL (typically http://localhost:5173)
3. Use the application:
   - View tasks in "Today", "Inbox", or "Completed" views
   - Use "Quick Add" to capture new tasks
   - Click "Focus" on a task to enter focus mode
   - Use "I'm Stuck" if you need help breaking down a task
   - Mark tasks as complete/incomplete by clicking the circle icon

## API Endpoints

- `GET /api/tasks` - Retrieve all tasks (with optional status and dueDate filtering)
- `POST /api/tasks` - Create a new task
- `PUT /api/tasks/:id` - Update a task (completion, rescheduling, editing)
- `DELETE /api/tasks/:id` - Delete a task

## Database Schema

- **projects**: id, name, color
- **tasks**: id, title, description, status, priority, dueDate, projectId, createdAt, completedAt
- **subtasks**: id, taskId, title, completed

## Customization

- Modify color schemes in `frontend/src/index.css` (Tailwind classes)
- Adjust API URL in `frontend/src/App.jsx` if needed
- Extend database schema in `backend/database.js`
- Add more API routes in `backend/server.js`

## Technologies Used

- **Backend**: Node.js, Express, SQLite (better-sqlite3)
- **Frontend**: React, Vite, Tailwind CSS, Lucide Icons, Axios
- **Development**: npm, Vite dev server

## License

MIT# focusflow
