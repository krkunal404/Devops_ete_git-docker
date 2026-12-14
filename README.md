# MERN To-Do List on Docker (React + Node.js + MongoDB)

A full-stack To-Do List application built with **React (Vite)**, **Node.js (Express + Mongoose)**, and **MongoDB**, containerized with a multi-stage `Dockerfile` and orchestrated with `docker-compose.yml`.

## Project Structure

- `frontend/` — React + Vite UI (built into static assets and served by Node.js)
- `backend/` — Express REST API (`/api/todos`, `/api/health`) + Mongoose `Todo` model
- `Dockerfile` — Multi-stage build (builds React frontend, then runs Node.js backend)
- `docker-compose.yml` — Runs `app` and `mongodb` on a custom bridge network (`todo-network`) with persistent storage (`mongo-data` volume)

---

## 0. Run Locally (Without Docker)

> **Prerequisite:** A running MongoDB instance on `mongodb://127.0.0.1:27017/tododb` (or set `$env:MONGO_URI` to your MongoDB Atlas connection string).

1. **Start the Node.js backend** (port `5000`):
   ```powershell
   cd backend
   npm install
   # Optional if using Atlas: $env:MONGO_URI="mongodb+srv://..."
   npm run dev
   ```

2. **Start the React frontend** (port `5173`, proxies `/api` to `http://localhost:5000`):
   ```powershell
   cd frontend
   npm install
   npm run dev
   ```

3. Open **http://localhost:5173** in your browser.

---

## 1. Build, Tag, and Push the Docker Image to Docker Hub

Replace `<your-dockerhub-username>` with your Docker Hub username:

```bash
# 1. Log in to Docker Hub
docker login

# 2. Build the Docker image
docker build -t todo-mern-app:latest .

# 3. Tag the image for Docker Hub
docker tag todo-mern-app:latest <your-dockerhub-username>/todo-mern-app:1.0
docker tag todo-mern-app:latest <your-dockerhub-username>/todo-mern-app:latest

# 4. Push the tagged image to Docker Hub
docker push <your-dockerhub-username>/todo-mern-app:1.0
docker push <your-dockerhub-username>/todo-mern-app:latest
```

---

## 2. Deploy with Docker Compose (Networking & Persistent Storage)

Start the Node.js application and MongoDB containers:

```bash
docker compose up -d --build
```

To deploy using your pushed Docker Hub image:

```powershell
# PowerShell
$env:DOCKER_IMAGE="<your-dockerhub-username>/todo-mern-app:1.0"
docker compose up -d
```

### What `docker-compose.yml` Configures
- **Custom Bridge Network (`todo-network`)**: Isolates the stack and lets `app` reach MongoDB via hostname `mongodb` (`mongodb://mongodb:27017/tododb`).
- **Persistent Volume (`mongo-data`)**: Mounted at `/data/db` inside `todo-mongodb`, preserving all tasks across `docker compose down` and `docker compose up`.
- **Healthcheck**: `app` waits until `mongodb` passes `mongosh --eval "db.adminCommand('ping')"`.

---

## 3. Verify the Application

1. Check running containers:
   ```bash
   docker compose ps
   ```
2. Check health endpoint:
   ```bash
   curl http://localhost:5000/api/health
   ```
3. Open the React UI in your browser:
   **http://localhost:5000**
4. Verify persistent storage:
   - Add a task in the UI, run `docker compose down`, then `docker compose up -d`, and refresh `http://localhost:5000` — your task will still be there.
