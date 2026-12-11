# Collaborative To-Do Server

A REST API for managing tasks in the Collaborative To-Do application. The server is built with Node.js, Express, and MongoDB/Mongoose.

## Features

- Create, read, update, and delete tasks
- Filter tasks by completion status
- JSON request and response bodies
- MongoDB persistence
- Development auto-reload with Nodemon

## Prerequisites

- Node.js and npm
- A MongoDB database, local or hosted

## Installation

1. Clone the repository and enter the server directory:

```powershell
cd "server"
```

2. Install dependencies:

```powershell
npm install
```

3. Create a `.env` file in the server directory:

```env
MONGO_URI=mongodb://127.0.0.1:27017/collaborative-todo
```

Replace the example connection string with your MongoDB connection URI.

## Running the Server

Production mode:

```powershell
npm start
```

Development mode:

```powershell
npm run dev
```

The server is configured to run on `http://localhost:5004`.
The port can be changed with the optional `PORT` environment variable.

The root endpoint is available at:

```text
GET http://localhost:5004/
```

## API Reference

Base URL:

```text
/api/tasks
```

### Task Fields

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `title` | string | Yes | - | Task title, trimmed and limited to 100 characters |
| `description` | string | No | - | Additional task details |
| `isCompleted` | boolean | No | `false` | Whether the task is completed |
| `dueDate` | date | No | - | Task due date |

### Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Health/API status message |
| `POST` | `/api/tasks` | Create a task |
| `GET` | `/api/tasks` | Get all tasks |
| `GET` | `/api/tasks?completed=true` | Get completed tasks |
| `GET` | `/api/tasks?completed=false` | Get incomplete tasks |
| `GET` | `/api/tasks/:id` | Get a task by ID |
| `PUT` | `/api/tasks/:id` | Update a task by ID |
| `DELETE` | `/api/tasks/:id` | Delete a task by ID |

### Create a Task

```powershell
curl -X POST http://localhost:5004/api/tasks `
  -H "Content-Type: application/json" `
  -d '{\"title\":\"Complete project README\",\"description\":\"Document setup and API usage\",\"dueDate\":\"2026-12-31\"}'
```

### Update a Task

```powershell
curl -X PUT http://localhost:5004/api/tasks/TASK_ID `
  -H "Content-Type: application/json" `
  -d '{\"isCompleted\":true}'
```

### Delete a Task

```powershell
curl -X DELETE http://localhost:5004/api/tasks/TASK_ID
```

## Project Structure

```text
server/
|-- config/
|   `-- taskdb.js       # MongoDB connection
|-- models/
|   `-- Task.js         # Mongoose task schema
|-- routes/
|   `-- taskRoutes.js   # Task API routes
|-- .env                # Local environment variables
|-- .gitignore
|-- index.js            # Express server entry point
`-- package.json
```

## Environment Variables

| Variable | Required | Description |
| --- | --- | --- |
| `MONGO_URI` | Yes | MongoDB connection string used by Mongoose |

Keep `.env` private and do not commit database credentials.

## Error Handling

Missing task records return `404 Not Found`. Invalid data or database operation failures are handled by the global Express error middleware and return an error response.