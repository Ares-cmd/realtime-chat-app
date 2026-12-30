# Real-Time Chat App

One-to-one and group chat with live messages, typing indicators, read receipts, and online status.

**Stack:** Node.js, Express, Socket.IO, MongoDB, Redis, React, Vite, Docker

## Features

- Register, log in, and log out with JWT. Passwords are hashed with bcrypt.
- One-to-one and group chats, with adding and removing members
- Send, edit, and delete messages, with paginated history
- Live message delivery, typing indicators, and read receipts over Socket.IO
- Online and offline status with last seen
- User search by name or email

## How it works

```
React client ── HTTP ──────► Express API ──► MongoDB (users, chats, messages)
      │
      └────── WebSocket ───► Socket.IO ───► chat rooms
```

1. The client sends a message over HTTP, and the API saves it in MongoDB.
2. The client then emits `send_message` with the message ID.
3. The server loads the saved message and sends it to everyone in that chat room.

Socket connections use the same JWT as the API.

## Run it

You need Docker. Create a `.env` file in the project root:

```
JWT_SECRET=replace-with-a-long-random-string
ALLOWED_ORIGINS=http://localhost:3000
```

Then start everything:

```bash
docker compose up --build
```

| Service | Address |
| --- | --- |
| Web app | http://localhost:3000 |
| API | http://localhost:5000 |
| Health check | http://localhost:5000/health |

## API

All routes except register and log in need an `Authorization: Bearer <token>` header.

| Method | Route | What it does |
| --- | --- | --- |
| POST | `/api/auth/register` | Create an account |
| POST | `/api/auth/login` | Log in |
| POST | `/api/auth/logout` | Log out |
| GET | `/api/auth/me` | Get the current user |
| GET, POST | `/api/chats` | List or create chats |
| GET, DELETE | `/api/chats/:id` | Get or delete a chat |
| POST | `/api/chats/:id/members` | Add members |
| DELETE | `/api/chats/:id/members/:userId` | Remove a member |
| GET | `/api/messages/:chatId` | Get messages, page by page |
| POST | `/api/messages` | Send a message |
| PUT, DELETE | `/api/messages/:id` | Edit or delete a message |
| PATCH | `/api/messages/:id/read` | Mark a message as read |
| GET | `/api/users/search` | Search users |
| PUT | `/api/users/profile` | Update your profile |

## Socket events

| Client sends | Server sends |
| --- | --- |
| `join_chat`, `leave_chat` | `user_joined_chat`, `user_left_chat` |
| `send_message` | `new_message` |
| `typing`, `stop_typing` | `user_typing`, `user_stop_typing` |
| `read_message` | `message_read` |
| | `user_online`, `user_offline` |

## Known gaps

- Socket events don't yet check that the user belongs to the chat.
- It runs on one server. Running several needs the Socket.IO Redis adapter.
- There are no automated tests yet.
