# LAN-Based Smart Classroom Communication System

This project implements a local area network (LAN)-based smart classroom communication system using WebRTC for media streaming and Socket.io for real-time messaging, signaling, and attendance.

## Project Features:
1. Teacher can start a classroom session.
2. Backend generates a session ID.
3. Students join using the session ID over LAN.
4. Automatic attendance is recorded on student join.
5. Teacher can share screen or presentation live.
6. Students can view the stream in real time.
7. Students can ask questions anonymously.
8. Teacher can view questions live.

## Tech Stack:
- **Frontend:** React.js, WebRTC APIs, Socket.io client
- **Backend:** Node.js, Express.js, Socket.io
- **Database:** MongoDB (preferred) or PostgreSQL

## Architecture Overview:
This system uses a hybrid architecture:
- **Client-Server:** for signaling, Q&A, and attendance using Socket.io.
- **Peer-to-Peer (WebRTC):** for direct media streaming between teacher and students. The backend does NOT handle media streams.

## How to Run the Project on LAN:

### 1. Frontend (Client)
Navigate to the `client` directory and install dependencies:
```bash
cd client
npm install
```
Then, start the React development server:
```bash
npm start
```

### 2. Backend (Server)
Navigate to the `server` directory and install dependencies:
```bash
cd server
npm install
```
Then, start the Node.js server:
```bash
node index.js
```

## Limitations:
- The system is designed for LAN-only operation; no internet-dependent services are used.
- Only the core features listed above are implemented.

## Demo / Placeholder Links Used:
- **STUN Server:** `stun:stun.l.google.com:19302`
  1. **What the link is used for:** This is a public STUN (Session Traversal Utilities for NAT) server.
  2. **Why it is needed:** STUN servers are used in WebRTC to discover the public IP address and port of a client behind a NAT (Network Address Translator). While a LAN-only setup might sometimes work without it, for more complex network configurations within a LAN (e.g., with multiple routers or firewalls), a STUN server helps peers establish a direct connection.
  3. **How and where I should replace it:** This link is currently used in `client/src/App.js` within the `createPeerConnection` function. For a strictly offline LAN-only environment, you should ideally set up your own local STUN server (e.g., using `coturn`). Once you have a local STUN server running, you would replace `'stun:stun.l.google.com:19302'` with the IP address and port of your local STUN server (e.g., `'stun:your_lan_ip:3478'`). If your LAN environment is simple enough for direct peer connections without STUN, you could also remove this entry entirely, but it's generally recommended to have one.
