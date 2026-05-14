# NeuroLearn AI

Phase 1 Initialization complete. The application consists of a Next.js 14 (App Router) frontend and an Express/MongoDB backend.

## Project Structure
- `/frontend` - Next.js 14, Tailwind CSS, dark futuristic UI
- `/backend` - Node.js, Express, MongoDB

## How to run the project

### 1. Setup Backend
1. Open a terminal and navigate to the `backend` folder:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Ensure MongoDB is running locally, or update the `MONGO_URI` in `backend/.env`.
4. Start the backend development server:
   ```bash
   npm run dev
   ```

### 2. Setup Frontend
1. Open another terminal and navigate to the `frontend` folder:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the frontend development server:
   ```bash
   npm run dev
   ```

### 3. View the Application
Open [http://localhost:3000](http://localhost:3000) in your browser.

> Note: The backend health check is available at [http://localhost:5000/api/health](http://localhost:5000/api/health).
