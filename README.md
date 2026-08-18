# LEARNING
# RealTimeChat (for PR-documentation)

A full-stack real-time messaging application with user authentication, online presence, direct messaging, and image sharing.

## Features

- **User authentication** — Sign up, log in, and log out with JWT stored in HTTP-only cookies
- **Real-time messaging** — Instant message delivery via Socket.io
- **Online presence** — See which contacts are currently online
- **Image sharing** — Send images in chat; profile pictures supported
- **Theme customization** — 30+ DaisyUI themes, persisted in local storage
- **Responsive UI** — Mobile-friendly chat layout built with Tailwind CSS

## Tech Stack

| Layer | Technologies |
|-------|-------------|
| Frontend | React 19, Vite, Zustand, React Router, Axios, Socket.io Client, Tailwind CSS, DaisyUI |
| Backend | Node.js, Express 5, Socket.io, MongoDB (Mongoose), JWT, bcryptjs |
| Media | Cloudinary |
| Auth | JWT in HTTP-only cookies |

## Project Structure

```
RealTimeChat/
├── backend/
│   └── src/
│       ├── index.js              # Server entry point
│       ├── controllers/          # Route handlers (auth, messages)
│       ├── middleware/           # JWT auth middleware
│       ├── models/               # Mongoose schemas (User, Message)
│       ├── routes/               # Express route definitions
│       └── lib/                  # DB, Socket.io, Cloudinary, JWT utils
├── frontend/
│   └── src/
│       ├── App.jsx               # Routes and auth gate
│       ├── pages/                # Home, Login, SignUp, Profile, Settings
│       ├── components/           # Chat UI (sidebar, messages, input)
│       ├── store/                # Zustand stores (auth, chat, theme)
│       └── lib/                  # Axios instance
└── package.json                  # Root build/start scripts
```

## Prerequisites

- [Node.js](https://nodejs.org/) (v18 or later recommended)
- [MongoDB](https://www.mongodb.com/) — local instance or [MongoDB Atlas](https://www.mongodb.com/atlas) cluster
- [Cloudinary](https://cloudinary.com/) account — for profile pictures and message images

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/samip-pudasaini/RealTimeChat.git
cd RealTimeChat
```

### 2. Install dependencies

```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

### 3. Configure environment variables

Create `backend/.env` from the example file:

```bash
cp backend/.env.example backend/.env
```

Edit `backend/.env` with your values (see [Environment Variables](#environment-variables) below).

### 4. Run in development

Start the backend and frontend in separate terminals:

```bash
# Terminal 1 — Backend (default port 5001)
cd backend
npm run dev

# Terminal 2 — Frontend (default port 5173)
cd frontend
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

## Environment Variables

Create a `backend/.env` file with the following:

| Variable | Description |
|----------|-------------|
| `PORT` | Backend server port (e.g. `5001`) |
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret key for signing JWT tokens |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |
| `NODE_ENV` | `development` or `production` |

Example:

```env
PORT=5001
MONGODB_URI=mongodb://localhost:27017/realtimechat
JWT_SECRET=your-secret-key-here
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret
NODE_ENV=development
```

> **Note:** `backend/.env` is gitignored. Never commit secrets to version control.

## Scripts

### Root

| Command | Description |
|---------|-------------|
| `npm run build` | Install dependencies and build the frontend for production |
| `npm start` | Start the backend (serves API + built frontend in production) |

### Backend (`backend/`)

| Command | Description |
|---------|-------------|
| `npm run dev` | Start with nodemon (hot reload) |
| `npm start` | Start with Node |

### Frontend (`frontend/`)

| Command | Description |
|---------|-------------|
| `npm run dev` | Start Vite dev server |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint |

## Production Deployment

1. Set `NODE_ENV=production` in `backend/.env`
2. Build the project from the root:

```bash
npm run build
```

3. Start the server:

```bash
npm start
```

In production, the backend serves the built frontend from `frontend/dist` and handles all API routes under `/api`.

## Architecture

```
┌─────────────────┐         HTTP (REST)          ┌─────────────────┐
│                 │ ────────────────────────────▶│                 │
│  React Frontend │         WebSocket            │  Express Server │
│  (port 5173)    │ ◀───────────────────────────▶│  (port 5001)    │
│                 │                              │                 │
└─────────────────┘                              └────────┬────────┘
                                                          │
                                              ┌───────────┴───────────┐
                                              │                       │
                                         MongoDB                Cloudinary
                                      (users, messages)         (images)
```

### Authentication Flow

1. User submits login or signup credentials to `/api/auth/login` or `/api/auth/signup`
2. Backend validates credentials, generates a JWT, and sets it in an HTTP-only cookie
3. Frontend stores the user object in Zustand (`useAuthStore`) and connects Socket.io with the user's ID
4. On page reload, `GET /api/auth/check` restores the session from the cookie

### Messaging Flow

1. User selects a contact in the sidebar → frontend fetches message history via `GET /api/message/:userId`
2. User sends a message → `POST /api/message/send/:receiverId`
3. Backend saves the message to MongoDB
4. If the receiver is online, backend emits `newMessage` to their socket
5. Receiver's frontend appends the message to the active chat (if that conversation is open)

### Online Presence

1. On login, the client connects to Socket.io with `?userId=<id>` in the query string
2. Backend maps `userId → socketId` in memory
3. On connect/disconnect, all clients receive `getOnlineUsers` with the list of online user IDs
4. The sidebar shows a green indicator for online contacts

## API Reference

All protected routes require a valid `jwt` cookie. The frontend sends cookies automatically via `withCredentials: true`.

Base URL: `http://localhost:5001/api` (development)

### Auth — `/api/auth`

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `POST` | `/signup` | No | Create a new account |
| `POST` | `/login` | No | Log in |
| `POST` | `/logout` | No | Clear session cookie |
| `GET` | `/check` | Yes | Get current authenticated user |
| `PUT` | `/update-profile` | Yes | Update profile picture |

**Signup / Login request body:**

```json
{
  "fullName": "Jane Doe",
  "email": "jane@example.com",
  "password": "password123"
}
```

Login only requires `email` and `password`.

**Update profile request body:**

```json
{
  "profilePic": "data:image/png;base64,..."
}
```

### Messages — `/api/message`

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `GET` | `/user` | Yes | List all users except the current user |
| `GET` | `/:userId` | Yes | Get message history with a user |
| `POST` | `/send/:receiverId` | Yes | Send a message |

**Send message request body:**

```json
{
  "text": "Hello!",
  "image": "data:image/png;base64,..."
}
```

Both `text` and `image` are optional, but at least one should be provided.

## Socket.io Events

| Event | Direction | Payload | Description |
|-------|-----------|---------|-------------|
| `getOnlineUsers` | Server → Client | `string[]` (user IDs) | Broadcast when users connect or disconnect |
| `newMessage` | Server → Client | Message object | Delivered to the receiver when a message is sent |

**Client connection:**

```javascript
io("http://localhost:5001", {
  query: { userId: "<mongoDB-user-id>" }
});
```

## Data Models

### User

| Field | Type | Notes |
|-------|------|-------|
| `email` | String | Required, unique |
| `fullName` | String | Required |
| `password` | String | Required, min 6 chars (hashed with bcrypt) |
| `profilePic` | String | Cloudinary URL, default `""` |

### Message

| Field | Type | Notes |
|-------|------|-------|
| `senderId` | ObjectId | Ref: User |
| `receiverId` | ObjectId | Ref: User |
| `text` | String | Optional |
| `image` | String | Cloudinary URL, optional |

Both models include Mongoose `timestamps` (`createdAt`, `updatedAt`).

## Frontend Routes

| Path | Page | Access |
|------|------|--------|
| `/` | Home (chat) | Authenticated |
| `/login` | Login | Guest only |
| `/signup` | Sign up | Guest only |
| `/profile` | Profile | Authenticated |
| `/settings` | Theme settings | Public |

## State Management

The frontend uses three Zustand stores:

- **`useAuthStore`** — Current user, login/signup/logout, Socket.io connection, online users list
- **`useChatStore`** — Contact list, selected user, messages, send/receive logic
- **`useThemeStore`** — Active DaisyUI theme (persisted in `localStorage` under `chat-theme`)

## License

ISC
