# SyncSpace

A real-time collaborative notes app — write and edit together, live.

## What it does
SyncSpace lets you create notes and collaborate on them in real time. Share a room code with anyone — they join, you both type, changes appear instantly on both screens.

## Features

**Authentication**
- Email & password register / login
- Google OAuth — one click sign in

**Notes**
- Create notes with a title
- Edit content in a clean minimal editor
- Delete notes you own
- All your notes in one dashboard

**Real-time Collaboration**
- Every note has a unique room code
- Share the code — anyone can join
- Changes sync live using WebSockets
- See how many users are online in the room

## Tech Stack

**Frontend** — React, Vite, Tailwind CSS, Socket.io Client, Axios, React Router

**Backend** — Node.js, Express, Socket.io, MongoDB, Mongoose, JWT, Passport.js, Google OAuth 2.0, bcryptjs

## License & Attribution

Licensed under the MIT License — see [LICENSE](./LICENSE) and [backend/LICENSE](./backend/LICENSE).

Based on the original `collabNotes` project (`Copyright (c) 2026 Deep` / [Deepak Sharma](https://www.linkedin.com/in/deepak-sharma-517279378/)).
