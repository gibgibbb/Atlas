# Atlas — Travel Itinerary Planner

## Introduction

Atlas is a full-stack Travel Itinerary Planner consisting of a Node.js/Express backend and a React (Vite) frontend. The backend exposes REST APIs for users, calendars, events, notifications and real-time socket utilities. The frontend is a Vite + React app that provides authentication flows and an interactive calendar UI.

## Core Features

- User registration, login, password reset and JWT-based auth (see backend controllers).
- Calendar and event management (create, update, delete events and activities).
- Invitations and notification system for events.
- Real-time updates via WebSocket utilities.
- Frontend: responsive calendar UI, event modals, and a notification bell component.

## Project Structure

- Atlas-BackEnd/TravelItineraryPlannerServer — backend server
  - See [server entry point](Atlas-BackEnd/TravelItineraryPlannerServer/server.js#L1)
  - API controllers: [controllers](Atlas-BackEnd/TravelItineraryPlannerServer/controllers)
  - Models: [models](Atlas-BackEnd/TravelItineraryPlannerServer/models)
  - Routes: [routes](Atlas-BackEnd/TravelItineraryPlannerServer/routes)
  - Config: [config/jwt.js](Atlas-BackEnd/TravelItineraryPlannerServer/config/jwt.js#L1)

- Atlas-FrontEnd/TravelItineraryPlanner — frontend app
  - See [frontend entry](Atlas-FrontEnd/TravelItineraryPlanner/src/main.jsx#L1)
  - Main app screens in `src`: `Login`, `Register`, `Home`, `Calendar`.
  - Reusable components in `src/components` (CalendarSidebar, EventModal, NotificationBell).

## Setup and Installation

Prerequisites:

- Node.js (v16+ recommended)
- npm (or yarn)

Backend

1. Open a terminal and change to the backend folder:

```bash
cd Atlas-BackEnd/TravelItineraryPlannerServer
```

2. Install dependencies:

```bash
npm install
```

3. Configure environment variables as needed.
   - The backend contains `config/jwt.js` for JWT-related settings — check that file and `server.js` for any required env vars.

4. Start the server:

```bash
# either
node server.js
# or, if a start script is defined
npm start
```

5. Confirm the listening port and API base URL by inspecting [server.js](Atlas-BackEnd/TravelItineraryPlannerServer/server.js#L1).

Frontend

1. In a new terminal, change to the frontend folder:

```bash
cd Atlas-FrontEnd/TravelItineraryPlanner
```

2. Install dependencies:

```bash
npm install
```

3. Start the dev server (Vite):

```bash
npm run dev
```

4. Open the app in the browser at the address printed by Vite (usually `http://localhost:5173`).

Notes

- The frontend's API client (see `src/utils/axios.js`) may contain the base URL used to reach the backend — update it to point to your backend dev URL.
- If you need to seed data, check `Employee.employees.json` at the repository root.

## Useful Files

- Backend server: [Atlas-BackEnd/TravelItineraryPlannerServer/server.js](Atlas-BackEnd/TravelItineraryPlannerServer/server.js#L1)
- Backend package: [Atlas-BackEnd/TravelItineraryPlannerServer/package.json](Atlas-BackEnd/TravelItineraryPlannerServer/package.json#L1)
- Frontend entry: [Atlas-FrontEnd/TravelItineraryPlanner/src/main.jsx](Atlas-FrontEnd/TravelItineraryPlanner/src/main.jsx#L1)
- Frontend package: [Atlas-FrontEnd/TravelItineraryPlanner/package.json](Atlas-FrontEnd/TravelItineraryPlanner/package.json#L1)

## Contributing

- Run both backend and frontend locally to test changes.
- Follow existing code style; open a branch per feature and submit a PR.

---
Created to summarize the Atlas-BackEnd and Atlas-FrontEnd projects and provide quick start instructions.
