
# To-Do App: Vite React Frontend & Node/Express/MongoDB Backend Integration

## Backend API Endpoints
- `POST   /tasks` &rarr; Add a new task (JSON: `{ title, description }`)
- `GET    /tasks` &rarr; Get all tasks
- `PUT    /tasks/:id` &rarr; Update a task (JSON: `{ title, description, completed }`)
- `DELETE /tasks/:id` &rarr; Delete a task

Each task object includes: `_id`, `title`, `description`, `completed`, `createdAt`.


## Connecting Frontend to Backend (Create React App)
1. In your React app, use the backend API endpoints above for all task operations.
2. For local development, set up a proxy in `frontend/package.json` to forward API requests to the backend:
   ```json
   // package.json (add this line)
   "proxy": "http://localhost:3001",
   ```
   Place this line at the root level of your `package.json` (not inside scripts or dependencies).
3. Now, all fetch requests to `/tasks` from the frontend will be proxied to the backend automatically.

## Example API Usage in React
```js
// Fetch all tasks
fetch('/tasks').then(res => res.json()).then(setTasks);

// Add a task
fetch('/tasks', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ title: 'New Task', description: 'Details' })
});

// Update a task
fetch(`/tasks/${id}`, {
  method: 'PUT',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ title, description, completed })
});

// Delete a task
fetch(`/tasks/${id}`, { method: 'DELETE' });
```

## Integration Tips for Agent AI
- Always use `/tasks` endpoints for CRUD operations.
- The backend expects and returns JSON.
- The `createdAt` field is set automatically by the backend.
- For local dev, ensure both frontend and backend are running.
- If deploying, update CORS and proxy settings as needed.

## Notes
- Ensure both frontend and backend servers are running during development.
- Update CORS settings in the backend if you deploy to production.
- For production, build the React app and serve it with a static server or integrate with the backend.
