# Task Management API

Lightweight Express 5 REST API for retrieving tasks from an in-memory collection and checking service health.

## Overview

This project demonstrates modular routing with Express Router (`src/routes/tasks.js`), numeric ID validation, basic HTTP error handling (`400` and `404`), and a health endpoint. Sample API output files (`api-responses.txt` and `task-responses.json`) are included at the repository root.

## Features

- List all tasks from the in-memory dataset
- Fetch a single task by numeric ID with validation (`400 Invalid ID format`, `404 Task not found`)
- Serve the task router under both `/tasks` and `/task`
- Health check endpoint returning status and process uptime

## Tech Stack

- **Runtime:** Node.js (CommonJS)
- **Framework:** Express 5 (`express`)

## Project Structure

```text
task-management-api/
├── src/
│   ├── index.js            # Express app entry point (port 3000)
│   └── routes/
│       └── tasks.js        # Task list and lookup router
├── api-responses.txt       # Sample single-task API output notes
├── task-responses.json     # Sample JSON output for task list
├── package.json
└── README.md
```

## API Endpoints

Base URL: `http://localhost:3000`

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Returns welcome text (`Task Management API is running!`) |
| `GET` | `/tasks` | Returns all tasks |
| `GET` | `/tasks/:id` | Returns a single task by numeric ID |
| `GET` | `/task` | Alias of `/tasks` (same router mount) |
| `GET` | `/task/:id` | Alias of `/tasks/:id` |
| `GET` | `/health` | Returns a JSON array with `status` and startup `uptime` |

### Sample Response (`GET /tasks/1`)

```json
{
  "id": 1,
  "title": "Learn Node.js",
  "completed": false,
  "priority": "high",
  "createdAt": "2025-11-03T11:17:28.224Z"
}
```

## Local Setup

### Prerequisites

- Node.js and npm

### Installation and Run

```bash
git clone https://github.com/nirob357/task-management-api.git
cd task-management-api
npm install
npm start
```

The server listens on `http://localhost:3000`.

## Scripts

| Command | Description |
| --- | --- |
| `npm start` | Run `node src/index.js` |

## License

This project is licensed under the `ISC` license as declared in `package.json`.
