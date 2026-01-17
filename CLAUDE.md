# CLAUDE.md - AI Development Guide

## Project Overview

**Neverending Story Pointer** is a real-time collaborative planning poker application for agile/scrum teams. It enables multiple users to connect to a shared session and simultaneously vote on story point estimates using the Fibonacci-inspired scale (1, 2, 3, 5, 8, 13).

The name is a playful reference to "The NeverEnding Story" movie, with the Falkor (luck dragon) image used as the logo.

## Architecture

This is a **monorepo** with separate frontend and backend applications:

```
neverending-story-pointer/
├── frontend/nsp-frontEnd/     # React + TypeScript frontend
├── server/nsp-backend/        # Express + Socket.io backend
├── CLAUDE.md                  # This file
└── README.md                  # Default CRA readme
```

### Tech Stack

| Layer | Technology | Version |
|-------|------------|---------|
| Frontend Framework | React | 17.0.2 |
| Language | TypeScript (frontend), JavaScript (backend) | TS 4.3.5 |
| Real-time Communication | Socket.io | 4.1.3 |
| Backend | Express.js | 4.17.1 |
| UI Framework | React Bootstrap | 2.0.0-beta.4 |
| CSS Framework | Bootstrap | 5.0.2 |
| Build Tool | Create React App | 4.0.3 |

## Quick Start

### Running the Application

**Backend (must start first):**
```bash
cd server/nsp-backend
npm install
node index.js
# Server runs on http://localhost:3001
```

**Frontend:**
```bash
cd frontend/nsp-frontEnd
npm install
npm start
# App runs on http://localhost:3000
```

### Development Workflow
1. Start the backend server first (port 3001)
2. Start the frontend dev server (port 3000)
3. Open browser to http://localhost:3000
4. Enter a username to join the voting session

## Codebase Structure

### Frontend (`/frontend/nsp-frontEnd/src/`)

```
src/
├── App.tsx              # Main component - connection logic, state management
├── index.tsx            # React DOM entry point
├── index.css            # Global styles
├── Components/
│   └── Room.tsx         # Voting room UI - displays users and point buttons
├── Classes/
│   ├── User.tsx         # Frontend user model (username, userId, point, isSelf)
│   └── SocketUser.tsx   # Socket communication model (userID, username, storypoints)
├── JS/
│   └── socket.js        # Socket.io client configuration
└── styles/
    ├── App.css          # Main app styles
    └── Room.css         # Room component styles (voting buttons, user display)
```

### Backend (`/server/nsp-backend/`)

```
nsp-backend/
├── index.js             # Express server + Socket.io event handlers
├── index.html           # Fallback HTML (not actively used)
└── package.json         # Backend dependencies
```

## Key Files Reference

### `App.tsx` - Main Application Component
- **Location:** `frontend/nsp-frontEnd/src/App.tsx`
- **Purpose:** Central hub for all application logic
- **Key State:**
  - `userName` - Input field value for username
  - `connected` - Boolean for connection status
  - `users` - Array of User objects in the session
- **Socket Events Handled:**
  - `connect_error` - Connection failure handling
  - `users` - Initial list of all connected users
  - `user connected` - New user joined
  - `user disconnected` - User left
  - `submit points` - Vote received from another user
- **Key Functions:**
  - `handleStoryPoints(user, points)` - Processes local vote selection
  - `submitPoints(user)` - Emits vote to server
  - `handleUserNameSelection()` - Initiates socket connection with auth

### `Room.tsx` - Voting Interface
- **Location:** `frontend/nsp-frontEnd/src/Components/Room.tsx`
- **Purpose:** Renders user list and voting buttons
- **Props:**
  - `users: User[]` - Array of connected users
  - `onSetStoryPoints: (user, points) => void` - Vote callback
- **Features:**
  - Displays all users with their current vote
  - Shows Fibonacci point buttons (1, 2, 3, 5, 8, 13)
  - Highlights current user's selected point

### `index.js` - Backend Server
- **Location:** `server/nsp-backend/index.js`
- **Purpose:** WebSocket server and connection management
- **Port:** 3001
- **CORS:** Configured for localhost:3000
- **Socket Events:**
  - `connection` - Builds user list, broadcasts new user
  - `disconnect` - Broadcasts user departure
  - `submit points` - Updates user's vote and broadcasts
  - `user added` - Broadcasts message to all clients
- **Middleware:** Authentication via handshake (validates username presence)

### Data Models

**User (Frontend)** - `frontend/nsp-frontEnd/src/Classes/User.tsx`
```typescript
class User {
  username: string;
  userId: string;
  point: string;      // Story point value as string
  isSelf: boolean;    // True if this is the current user
}
```

**SocketUser** - `frontend/nsp-frontEnd/src/Classes/SocketUser.tsx`
```typescript
class SocketUser {
  userID: string;
  username: string;
  storypoints: number;  // Story point value as number
}
```

## Data Flow

### Connection Flow
1. User enters username in `App.tsx` input field
2. `handleUserNameSelection()` sets socket auth and calls `socket.connect()`
3. Backend middleware validates username via `socket.handshake.auth`
4. Backend emits `users` event with current user list to new user
5. Backend broadcasts `user connected` to all other clients
6. Frontend updates state and renders `Room` component

### Voting Flow
1. User clicks point button in `Room.tsx`
2. `onSetStoryPoints` callback triggers `handleStoryPoints()` in App.tsx
3. Local state updates immediately for responsiveness
4. `SocketUser` object created and sent via `submitPoints()`
5. Socket emits `submit points` event to server
6. Server broadcasts vote to all other clients
7. Other clients receive `submit points` event and update their user arrays

## Socket Events Reference

| Event | Direction | Payload | Purpose |
|-------|-----------|---------|---------|
| `users` | Server → Client | `User[]` | Initial user list on connect |
| `user connected` | Server → Clients | `{userID, username, storypoints}` | New user joined |
| `user disconnected` | Server → Clients | `{userID, username}` | User left |
| `submit points` | Bidirectional | `SocketUser` | Vote submission/broadcast |
| `user added` | Bidirectional | message | General broadcast (unused) |
| `connect_error` | Server → Client | Error | Connection failure |

## Styling

- **Bootstrap 5** provides base components and grid system
- **React Bootstrap** wraps Bootstrap components for React
- **Custom CSS** in `/styles/` for app-specific styling:
  - `.dot` - Unselected voting button (gray circle)
  - `.dot-selected` - Selected voting button (dark red circle)
  - `.dot:hover` - Hover state (goldenrod)
  - `.user-alignment` - Flexbox centering for user names

## Known Issues & Technical Debt

1. **Socket event listeners in render scope** - `App.tsx` sets up socket listeners on every render without cleanup. Should use `useEffect` with proper cleanup.

2. **State mutation patterns** - Some array operations mutate state directly instead of using immutable patterns (e.g., `userArray?.push()`).

3. **Type inconsistencies** - `point` is `string` in `User` but `storypoints` is `number` in `SocketUser`, requiring conversions.

4. **Unused imports** - `socket` is imported in `Room.tsx` but not used.

5. **Hardcoded URL** - Backend URL is hardcoded in `socket.js` as `localhost:3001`.

6. **No room/session support** - All users join a single global room. No concept of separate voting sessions.

7. **Votes always visible** - No "reveal" mechanism to hide votes until everyone has voted.

8. **No persistence** - All data is in-memory; lost on server restart.

## Testing

```bash
cd frontend/nsp-frontEnd
npm test
```

Uses Jest and React Testing Library (configured via Create React App).

## Build & Deployment

**Frontend build:**
```bash
cd frontend/nsp-frontEnd
npm run build
# Output in /build directory
```

**Backend:** No build step required (vanilla JavaScript).

## Environment Variables

Currently none. Backend URL is hardcoded. Future consideration:
- `REACT_APP_SOCKET_URL` - Backend WebSocket URL
- `PORT` - Backend server port

## Contributing Guidelines

When making changes:
1. Follow existing TypeScript patterns in frontend
2. Use React Bootstrap components for UI consistency
3. Emit socket events through the centralized `socket` instance
4. Keep business logic in `App.tsx`, presentation in components
5. Test real-time features with multiple browser windows
