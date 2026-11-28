# VESTIQ — Smart Wardrobe Manager

Submission-ready full-stack local web app for managing a wardrobe, generating outfit plans, tracking wear history, analysing colours, and asking a personal style assistant. It uses the VESTIQ name and supplied logo at `public/vestiq-logo.png`.

## Requirements

- Node.js 22 or newer (required because the application uses Node's built-in SQLite support)

## Run the application

1. Extract `VESTIQ-fullstack.zip`.
2. Open the extracted folder in PowerShell or Command Prompt.
3. Run `node server.js`.
4. Visit `http://127.0.0.1:4173` in a browser.

The application automatically creates `vestiq.db`, an SQLite database, and adds sample wardrobe data on the first run. No `npm install` or Internet connection is needed.

If port 4173 is unavailable, run `set PORT=4174 && node server.js` in Command Prompt, or `$env:PORT=4174; node server.js` in PowerShell, then use `http://127.0.0.1:4174`.

## Backend features

- REST API for clothing: create, view, update, delete, and mark worn
- SQLite-backed sign-up and log-in with salted password hashes
- SQLite persistence for clothing, wear counts, occasions, outfit plans, and chat history
- Dashboard analytics endpoint
- Dynamic outfit generation that favours least-worn items
- Fashion assistant endpoint that responds based on the wardrobe

## API routes

`GET /api/health`, `POST /api/auth/signup`, `POST /api/auth/login`, `GET|POST /api/clothing`, `PATCH|DELETE /api/clothing/:id`, `POST /api/clothing/:id/wear`, `GET|POST /api/occasions`, `DELETE /api/occasions/:id`, `GET /api/plans`, `POST /api/plans/generate`, and `POST /api/chat`.
