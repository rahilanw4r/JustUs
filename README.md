# JustUs

A random video and text chat for the web. There are no profiles: add a few interests, pick a country and get matched with someone.

## How it works

- Matching tries shared interests first, then country, then anyone waiting
- Video runs peer to peer over WebRTC (`simple-peer`)
- A small Socket.IO server handles matching, signaling and text messages
- Your country is pre-filled from your IP address using [ipapi.co](https://ipapi.co)

## Built with

Next.js, React, TypeScript, Tailwind CSS, Socket.IO and Express.

## Run locally

Start the server:

```bash
cd server
npm install
PORT=3001 npm start
```

In a second terminal, from the repository root:

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Deploy

The web app includes a `netlify.toml`. Host `server/` on any Node.js host and set `NEXT_PUBLIC_SOCKET_URL` to its address.

## Status

Beta. Reporting a user ends the chat and writes a server log line. There is no moderation system yet.
