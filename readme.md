# Trading dashboard — learning project

A full-stack web development exercise inspired by the idea of a brokerage dashboard. This is an independent learning project, not an official Zerodha product or a service for live trading.

## Structure

- `frontend/` — public-facing React application.
- `dashboard/` — dashboard UI.
- `backend/` — Express API, MongoDB models and authentication routes.

## Development

Install dependencies in each application folder with `npm install`. Check the scripts in each folder's `package.json` for the appropriate local start command. The backend requires a local or authorized MongoDB connection and authentication configuration supplied through environment variables.

### Backend configuration

In `backend/`, copy `.env.example` to `.env` and set the three variables. Use a local MongoDB instance or an authorized connection string, and generate a new random signing key for `TOKEN_KEY` (do not copy a key into Git). For example, `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` generates a random value locally. Keep the output private.

```bash
cd backend
npm ci
npm start
```

The development API defaults to port 3002. Start the frontend and dashboard from their own directories using their documented `npm start` scripts; run them on distinct ports.

Do not commit actual credentials. Use a private local environment file and rotate any real credentials that have previously appeared in Git history.

This project is intended for learning application architecture and authentication, not financial advice or actual order execution.
