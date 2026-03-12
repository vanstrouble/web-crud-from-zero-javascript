# JavaScript CRUD From Scratch

An educational CRUD project built with vanilla JavaScript and no UI libraries.

The goal of this repository is to show how a small frontend application can be organized without frameworks while still keeping clear separation between presentation, state, use cases, and data mapping. The project includes a lightweight local API powered by `json-server` and a frontend served with Vite.

![CRUD web view](public/screenshot.png)

## Overview

This app lets you manage users through a simple interface that supports:

- Loading users from a local API
- Paginating through results
- Creating new users
- Editing existing users
- Deleting users
- Validating form input before saving

The UI is intentionally small and direct so the focus stays on the JavaScript architecture and CRUD flow.

## Tech Stack

- Vanilla JavaScript (ES modules)
- Vite for local development
- `json-server` as a mock backend
- Plain CSS

## Project Purpose

This project is meant to be educational. Instead of relying on frameworks or external state-management libraries, it demonstrates how to build a CRUD application from zero using:

- DOM manipulation by hand
- A simple in-memory store for UI state
- Use-case modules for data operations
- Mapper functions to adapt API data to frontend models
- Reusable presentation modules for table, modal, pagination, and actions

## Getting Started

### Requirements

- Node.js
- pnpm

### Installation

```bash
pnpm install
```

### Environment Variables

The frontend reads the API URL from `.env`:

```env
VITE_BASE_URL=http://localhost:3001
```

An `.env.template` file is also included as a reference.

## Running the Project

You need two terminals: one for the mock server and one for the frontend.

### 1. Start the mini server

```bash
pnpm run server
```

This runs `json-server` with the local database in `server/db.json` on port `3001`.

### 2. Start the frontend

```bash
pnpm run dev
```

Vite will start the frontend development server. Once both processes are running, open the URL shown by Vite in your browser.

## Available Scripts

- `pnpm run dev`: starts the Vite development server
- `pnpm run build`: creates a production build
- `pnpm run preview`: previews the production build locally
- `pnpm run server`: starts the local mock API on port `3001`

## How It Works

The application starts in `src/main.js`, renders the main layout, and mounts the users app.

The user flow is split into small modules:

- `src/users/store`: keeps the current page, loaded users, and page metadata
- `src/users/usecases`: contains the CRUD-related operations such as loading, saving, and deleting users
- `src/users/mappers`: translates API fields like `first_name` into frontend-friendly fields like `firstName`
- `src/users/models`: defines the `User` model used by the frontend
- `src/users/presentation`: renders the table, modal, add button, and pagination controls

This structure keeps the rendering logic separate from the API logic and makes the project easier to study and extend.

## Data Source

The local API uses the dataset stored in `server/db.json`. User records include fields such as:

- `id`
- `first_name`
- `last_name`
- `balance`
- `isActive`
- `avatar`
- `gender`

On the frontend, those fields are mapped into a cleaner model with names like `firstName` and `lastName`.

## Learning Highlights

This repository is useful if you want to study:

- CRUD operations with the Fetch API
- Client-side pagination
- Form handling and validation in vanilla JavaScript
- Basic state management without external libraries
- Separation of concerns in a small frontend project
- Mock API development for local practice

## Project Structure

```text
.
├── public/
├── server/
│   ├── db-backup.json
│   └── db.json
├── src/
│   ├── main.js
│   ├── style.css
│   └── users/
│       ├── users-app.js
│       ├── mappers/
│       ├── models/
│       ├── presentation/
│       ├── store/
│       └── usecases/
├── index.html
└── package.json
```

## Notes

- The backend is intentionally simple and designed for local development only.
- The project favors clarity and learning value over abstraction or optimization.
- Because this is a teaching project, the code is organized so each concern can be studied independently.

## License

This project is distributed under the terms of the license included in this repository.
