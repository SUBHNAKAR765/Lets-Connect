# Apna Connect — Full-Stack Video Conferencing App

A real-time video conferencing web application built with React and Node.js, supporting multi-user video calls, in-meeting chat, screen sharing, meeting history, and host controls — all powered by WebRTC and Socket.io.

---

## Table of Contents

1. [Tech Stack](#tech-stack)
2. [Project Structure](#project-structure)
3. [Architecture Overview](#architecture-overview)
4. [Features](#features)
5. [Pages & Components](#pages--components)
6. [Backend — API Reference](#backend--api-reference)
7. [Database Models](#database-models)
8. [Socket.io Events](#socketio-events)
9. [Authentication Flow](#authentication-flow)
10. [WebRTC Flow](#webrtc-flow)
11. [Environment & Configuration](#environment--configuration)
12. [Getting Started](#getting-started)

---

## Tech Stack

### Frontend
| Technology | Version | Purpose |
|---|---|---|
| React | 18.2 | UI framework |
| React Router v6 | 6.21 | Client-side routing |
| Material UI (MUI) | 5.15 | UI components & icons |
| Socket.io-client | 4.7 | Real-time communication |
| Axios | 1.6 | HTTP requests to backend |

### Backend
| Technology | Version | Purpose |
|---|---|---|
| Node.js + Express | 4.18 | REST API server |
| Socket.io | 4.7 | WebSocket signaling server |
| MongoDB + Mongoose | 8.0 | Database & ODM |
| bcrypt | 5.1 | Password hashing |
| crypto (Node built-in) | — | Token generation |

---

## Project Structure

```
Lets-Connect-main/
├── frontend/
│   ├── public/
│   │   ├── index.html
│   │   ├── mobile.png          # Landing page illustration
│   │   └── logo3.png           # Home page illustration
│   └── src/
│       ├── contexts/
│       │   └── AuthContext.jsx  # Global auth state + API calls
│       ├── pages/
│       │   ├── landing.jsx      # Public landing page
│       │   ├── authentication.jsx # Login / Register / Forgot / Reset
│       │   ├── home.jsx         # Dashboard (create/join meeting)
│       │   ├── VideoMeet.jsx    # Full video meeting room
│       │   └── history.jsx      # Past meetings list
│       ├── utils/
│       │   └── withAuth.jsx     # HOC — route protection
│       ├── styles/              # CSS modules & stylesheets
│       ├── environment.js       # Backend URL config (dev/prod toggle)
│       └── App.js               # Router setup
│
└── backend/
    └── src/
        ├── models/
        │   ├── user.model.js    # User schema
        │   └── meeting.model.js # Meeting history schema
        ├── controllers/
        │   ├── user.controller.js   # Auth + history logic
        │   └── socketManager.js     # All Socket.io room logic
        ├── routes/
        │   └── users.routes.js  # Express route definitions
        └── app.js               # Entry point, DB connection
```

---

## Architecture Overview

```
Browser (React)
    │
    ├── HTTP (Axios) ──────────────► Express REST API ──► MongoDB
    │                                  (port 8000)
    │
    └── WebSocket (Socket.io) ─────► Socket.io Server
              │                        (same port 8000)
              │
              └── WebRTC Peer-to-Peer (after signaling)
                  (direct browser-to-browser video/audio)
```

- The backend serves both the REST API and the Socket.io signaling server on **port 8000**.
- The frontend runs on **port 3000** (React dev server).
- Video/audio streams flow **directly between browsers** via WebRTC (peer-to-peer). The server only handles signaling (SDP offers/answers and ICE candidates).

---

## Features

### Core
- User registration and login with hashed passwords (bcrypt)
- Token-based session management (random hex token stored in localStorage)
- Forgot password / reset password flow (token-based)
- Create a new meeting with an auto-generated 16-character UUID code
- Join any meeting by entering a meeting code
- Guest join (no login required — directly navigates to a meeting URL)
- Meeting history — view all past meetings with date, time, duration, and participants

### Video Meeting Room
- Multi-user HD video via WebRTC (peer-to-peer)
- Toggle camera on/off
- Toggle microphone on/off
- Screen sharing
- In-meeting real-time chat with message sound notifications
- Toast notifications for join/leave/chat events
- Participants panel showing all users in the call
- Raise hand / lower hand
- Grid layout and Spotlight layout (click a tile to spotlight)
- Meeting timer (shows elapsed time since joining)
- Copy meeting code / share meeting link
- Lobby screen — preview camera/mic before joining, enter display name

### Host Controls
- Waiting room — guests wait for host approval before entering
- Admit or deny users from the waiting room
- Mute all participants at once
- Meeting recording — records all video tiles + audio into a composite `.webm` file, auto-downloads on stop
- Host is automatically reassigned if the original host leaves

---

## Pages & Components

### `/` — Landing Page (`landing.jsx`)
- Public page, no auth required
- Navigation: Join as Guest, Register, Login, Get Started
- "Join as Guest" navigates directly to `/aljk23` (a hardcoded guest room)

### `/auth` — Authentication Page (`authentication.jsx`)
- 4 form states managed by a single `formState` integer:
  - `0` → Sign In (username + password)
  - `1` → Sign Up (name + username + password)
  - `2` → Forgot Password (username → returns reset token)
  - `3` → Reset Password (reset token + new password)
- On successful login, JWT-like token is saved to `localStorage` and user is redirected to `/home`
- On successful register, switches back to login form with a success snackbar

### `/home` — Dashboard (`home.jsx`)
- Protected by `withAuth` HOC — redirects to `/auth` if no token
- Create a new meeting: generates a UUID code, saves to history, shows a banner with copy link + start button
- Join a meeting: enter a code and click "Join Now" or press Enter
- Share: copies the full meeting URL to clipboard
- Navigation to `/history` and logout button

### `/:url` — Video Meeting Room (`VideoMeet.jsx`)
- The meeting code is taken directly from the URL path (`window.location.pathname`)
- Two phases:
  1. **Lobby** — camera/mic preview, enter display name, click "Join Now"
  2. **Meeting room** — full video call interface
- WebRTC connections are stored in a `connections` object keyed by socket ID
- Uses Google STUN server: `stun:stun.l.google.com:19302`

### `/history` — Meeting History (`history.jsx`)
- Fetches all meetings for the logged-in user via token
- Displays meeting code, date, time, duration, participant count and names
- "Rejoin" button navigates back to that meeting room

---

## Backend — API Reference

Base URL: `http://localhost:8000/api/v1/users`

| Method | Endpoint | Body / Params | Description |
|---|---|---|---|
| POST | `/register` | `{ name, username, password }` | Register a new user. Hashes password with bcrypt (salt 10). Returns 201 on success, 302 if username taken. |
| POST | `/login` | `{ username, password }` | Validates credentials, generates a random hex token, saves it to the user document, returns `{ token }`. |
| GET | `/get_all_activity` | Query: `?token=...` | Finds user by token, returns all their meetings sorted by date descending. |
| POST | `/add_to_activity` | `{ token, meeting_code, duration?, participants? }` | Finds user by token, saves a new Meeting document. |
| POST | `/forgot_password` | `{ username }` | Generates a 32-byte hex reset token, saves it with a 1-hour expiry. Returns `{ resetToken }` directly (in production this would be emailed). |
| POST | `/reset_password` | `{ resetToken, newPassword }` | Validates token and expiry, hashes new password, clears reset fields. |

---

## Database Models

### User Model (`user.model.js`)
```
{
  name:             String  (required)
  username:         String  (required, unique)
  password:         String  (required, bcrypt hashed)
  token:            String  (session token, set on login)
  resetToken:       String  (password reset token)
  resetTokenExpiry: Date    (1 hour from generation)
}
```

### Meeting Model (`meeting.model.js`)
```
{
  user_id:      String   (username of the user who joined)
  meetingCode:  String   (the room code)
  date:         Date     (defaults to now)
  duration:     Number   (seconds, defaults to 0)
  participants: [String] (array of participant names)
}
```

---

## Socket.io Events

### Client → Server

| Event | Payload | Description |
|---|---|---|
| `join-call` | `(path, username)` | Join a room. First user becomes host and enters directly. All subsequent users go to the waiting room. |
| `signal` | `(toSocketId, message)` | Forward WebRTC SDP or ICE candidate to a specific peer. |
| `chat-message` | `(data, sender)` | Broadcast a chat message to all room members. |
| `admit-user` | `(waitingSocketId)` | Host admits a user from the waiting room. |
| `deny-user` | `(waitingSocketId)` | Host denies a user from the waiting room. |
| `raise-hand` | `(username)` | Broadcast hand-raise to all room members. |
| `lower-hand` | `(username)` | Broadcast hand-lower to all room members. |
| `mute-all` | — | Host mutes all participants. |
| `unmute-all` | — | Host unmutes all participants. |

### Server → Client

| Event | Payload | Description |
|---|---|---|
| `user-joined` | `(socketId, members[], usernames[], host)` | Sent to all room members when someone is admitted. Triggers WebRTC offer creation. |
| `user-left` | `(socketId)` | Sent when a user disconnects. |
| `signal` | `(fromSocketId, message)` | Relayed WebRTC SDP/ICE from another peer. |
| `chat-message` | `(data, sender, senderSocketId)` | Incoming chat message. |
| `waiting-room` | `{ hostName }` | Sent to a user placed in the waiting room. |
| `waiting-room-update` | `[{ socketId, username }]` | Sent to host when waiting room changes. |
| `denied-entry` | — | Sent to a user who was denied by the host. |
| `you-are-host` | — | Sent when host role is reassigned after original host leaves. |
| `hand-raised` | `(socketId, username)` | Broadcast when a user raises hand. |
| `hand-lowered` | `(socketId)` | Broadcast when a user lowers hand. |
| `force-mute` | — | Sent to all non-host participants when host mutes all. |
| `force-unmute` | — | Sent when host unmutes all. |
| `host-changed` | `(newHostSocketId)` | Sent when host is reassigned. |

---

## Authentication Flow

```
Register:
  User fills name/username/password
    → POST /register
    → bcrypt.hash(password, 10)
    → Save User to MongoDB
    → Return 201

Login:
  User fills username/password
    → POST /login
    → Find user by username
    → bcrypt.compare(password, user.password)
    → Generate crypto.randomBytes(20).toString('hex') as token
    → Save token to user document
    → Return { token }
    → Frontend saves token to localStorage
    → Redirect to /home

Route Protection (withAuth HOC):
  On mount → check localStorage.getItem('token')
  If missing → redirect to /auth
  If present → render the protected component

Logout:
  localStorage.removeItem('token') → navigate to /auth
```

---

## WebRTC Flow

```
User A joins room (first) → becomes host, enters directly
User B joins room → placed in waiting room
Host admits User B → server emits 'user-joined' to all members

On 'user-joined':
  → Create RTCPeerConnection for each member
  → Add local media stream
  → If self just joined → create SDP Offer for each existing peer
  → Send offer via socket 'signal' event

On 'signal' (SDP offer received):
  → setRemoteDescription(offer)
  → createAnswer()
  → setLocalDescription(answer)
  → Send answer back via 'signal'

On 'signal' (ICE candidate):
  → addIceCandidate(candidate)

STUN Server: stun:stun.l.google.com:19302
  (helps peers discover their public IP for NAT traversal)
```

---

## Environment & Configuration

### Frontend — `src/environment.js`
```js
let IS_PROD = false;
const server = IS_PROD
  ? "https://apnacollegebackend.onrender.com"  // production
  : "http://localhost:8000";                    // development
```
Toggle `IS_PROD = true` to point at the deployed backend.

### Backend — `src/app.js`
The MongoDB connection string is hardcoded:
```js
await mongoose.connect("mongodb+srv://<user>:<password>@cluster0.xxxxx.mongodb.net/")
```
Replace this with your own MongoDB Atlas connection string before running.

---

## Getting Started

### Prerequisites
- Node.js (v16+)
- A MongoDB Atlas cluster (free tier works)

### 1. Backend
```bash
cd backend
npm install
npm run dev        # starts with nodemon on port 8000
```

### 2. Frontend
```bash
cd frontend
npm install
npm start          # starts React dev server on port 3000
```

### 3. Open the app
Navigate to `http://localhost:3000`

---

## Key Design Decisions

- **Token auth over JWT**: The session token is a random hex string stored in MongoDB. Simple and stateful — no JWT signing/verification needed.
- **Peer-to-peer WebRTC**: Video/audio never passes through the server, reducing server load. The server only relays signaling messages (SDP + ICE).
- **Waiting room via Socket.io**: The first user to join a room is automatically the host. All others wait until admitted, giving the host full control.
- **Recording via Canvas API**: The recording feature composites all video tiles onto a single canvas, merges all audio streams via Web Audio API, and records using MediaRecorder into a `.webm` file downloaded locally.
- **Host reassignment**: If the host disconnects, the next member in the room's member array automatically becomes the new host.
