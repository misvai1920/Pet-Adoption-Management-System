# Pet Adoption Management System Backend

This is the backend for the Pet Adoption Management System.

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy the environment file:
   ```bash
   copy .env.example .env
   ```
3. Update the values in `.env`.
4. Start development server:
   ```bash
   npm run dev
   ```

## Default endpoints

- `GET /` — health check
- `POST /api/auth/register` — register a new user
- `POST /api/auth/login` — login a user
