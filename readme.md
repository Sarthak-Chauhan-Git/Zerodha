# Trading dashboard — learning project

A full-stack web development exercise inspired by the idea of a brokerage dashboard. This is an independent learning project, not an official Zerodha product or a service for live trading.

## Structure

- `frontend/` — public-facing React application.
- `dashboard/` — dashboard UI.
- `backend/` — Express API, MongoDB models and authentication routes.

## Development

Install dependencies in each application folder with `npm install`. Check the scripts in each folder's `package.json` for the appropriate local start command. The backend requires a local or authorized MongoDB connection and authentication configuration supplied through environment variables.

Do not commit actual credentials. Use a private local environment file and rotate any real credentials that have previously appeared in Git history.

This project is intended for learning application architecture and authentication, not financial advice or actual order execution.
