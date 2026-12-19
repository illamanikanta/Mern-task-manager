# Task Manager — MERN sample

A small full-stack task manager built with **MongoDB, Express.js, React.js, and Node.js**. It is intended as a learning and demonstration project.

## Features

- Create tasks with a title and optional description
- List tasks from newest to oldest
- Mark tasks as complete or incomplete
- Filter all, active, and completed tasks
- Delete tasks
- Client- and server-side validation
- Loading, empty, and error states
- MongoDB persistence through Mongoose

## Project structure

```text
frigga-task-manager/
├── server/
│   ├── config/db.js              # MongoDB connection
│   ├── middleware/errorHandler.js # API error responses
│   ├── models/Task.js            # Mongoose schema and validation
│   ├── routes/tasks.js           # REST endpoints
│   ├── tests/taskModel.test.js   # Model validation tests
│   └── index.js                  # Express server entry point
├── client/
│   ├── src/App.jsx               # React UI and state
│   ├── src/api.js                # Fetch API client
│   ├── src/main.jsx              # React entry point
│   └── src/styles.css            # UI styling
├── .env.example
├── package.json
└── README.md
```

## Architecture

```text
React frontend
    │  relative /api requests
    ▼
Vite development proxy (development only)
    │
    ▼
Express API
    │
    ▼
Mongoose models and validation
    │
    ▼
MongoDB
```

The React app calls relative `/api` URLs. During development, Vite proxies those requests to the Express server. In production, serve the React build and API from the same origin or configure an explicit API origin.

## Run locally

### Prerequisites

- Node.js 18 or newer and npm
- A running MongoDB instance

### Setup

```bash
cd frigga-task-manager
cp .env.example .env
npm install
npm --prefix client install
```

Set `MONGODB_URI` in `.env` if your MongoDB connection differs from the example. Then start both processes:

```bash
npm run dev
```

- React app: `http://localhost:5173`
- API health check: `http://localhost:5000/api/health`

To create a production frontend build:

```bash
npm --prefix client run build
```

## API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/tasks` | List tasks |
| POST | `/api/tasks` | Create a task with `title` and optional `description` |
| PATCH | `/api/tasks/:id` | Update `title`, `description`, or `completed` |
| DELETE | `/api/tasks/:id` | Delete a task |
| GET | `/api/health` | Check API availability |

Example create request:

```json
{
  "title": "Learn Express",
  "description": "Build a small REST API"
}
```

## Tests

The model tests use Node's built-in test runner and do not require a running MongoDB server:

```bash
npm test
```

## Verification performed

- `npm test`: **3 tests passed**
- `npm --prefix client run build`: **successful**
- Server JavaScript syntax checks: **passed**

A full MongoDB-backed API run was not performed because MongoDB is not installed in the current environment. Start MongoDB and set `MONGODB_URI` before testing the complete application.

## AI assistance and assessment use

This sample was generated with AI assistance. **No Code0 extension was used**, and no GitHub repository or assessment submission was created. Before using it for an assessment, independently install, run, test, and understand the code, and replace this note with an accurate account of your own tool use if the assessment requires it.
