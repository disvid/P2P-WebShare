# P2P Web Share

## Overview

P2P Web Share is a decentralized browser-to-browser file sharing application built using React, Node.js, Socket.IO, and WebRTC. Files are transferred directly between peers without being uploaded to or stored on a central server.

The signaling server is only responsible for establishing the connection between peers. Once connected, all file data is transferred directly through a WebRTC DataChannel.

---

## Live Demo
Frontend: https://p2p-share-frontend-39c2n5k08-dishika-s-projects.vercel.app/

## Source Code

Frontend Repository:
https://github.com/disvid/p2p-share-frontend

Backend Repository:
https://github.com/disvid/p2p-share-backend

## Demo Video

https://youtube.com/...
## Features

- Direct peer-to-peer file transfer
- Unique room-based sharing links
- Real-time transfer progress tracking
- Transfer speed monitoring
- SHA-256 file integrity verification
- Automatic file download
- Connection status monitoring
- Graceful disconnect handling
- Responsive user interface
- No server-side file storage

---

## Tech Stack

### Frontend

- React 18
- Vite
- Tailwind CSS
- React Router DOM
- Socket.IO Client

### Backend

- Node.js
- Express.js
- Socket.IO

### Communication

- WebRTC
- RTCDataChannel

### Security

- Web Crypto API
- SHA-256 Hash Verification

---

## System Architecture

```text
                 Signaling Server
                        |
                    Socket.IO
                        |
      ---------------------------------
      |                               |
      |                               |
      v                               v

 Sender Browser  <==== WebRTC ====> Receiver Browser

            Direct File Transfer
```

The signaling server only handles WebRTC negotiation. File data never passes through the server.

---

## Workflow

### 1. Room Creation

The sender selects a file and creates a room.

Example:

```text
https://your-domain.com/room/abc123
```

The generated link is shared with the receiver.

### 2. Room Join

The receiver opens the room link and joins the room.

### 3. Signaling

The signaling server exchanges:

- Offer
- Answer
- ICE Candidates

between both peers.

### 4. WebRTC Connection

A direct peer-to-peer connection is established.

```text
Sender Browser
       |
       |
 RTCDataChannel
       |
       |
Receiver Browser
```

### 5. File Transfer

The file is split into chunks and transferred through the WebRTC DataChannel.

Transfer Configuration:

- Chunk Size: 16 KB
- Maximum File Size: 50 MB

### 6. Integrity Verification

Sender:

```text
SHA-256(original file)
```

Receiver:

```text
SHA-256(received file)
```

Verification:

```text
Sender Hash == Receiver Hash
```

Result:

```text
✓ File Verified
```

or

```text
✗ File Corrupted
```

### 7. File Reconstruction

The receiver:

1. Reassembles all chunks
2. Creates a Blob object
3. Automatically downloads the file

---

## Socket.IO Events

### Client → Server

- join-room
- offer
- answer
- ice-candidate

### Server → Client

- peer-joined
- offer
- answer
- ice-candidate
- peer-disconnected

---

## WebRTC Signaling Flow

```text
Sender                    Server                    Receiver
  |                          |                           |
  |------ Offer -----------> |                           |
  |                          | ------ Offer ----------> |
  |                          |                           |
  |                          | <------ Answer --------- |
  | <------ Answer --------- |                           |
  |                          |                           |
  | --- ICE Candidate -----> |                           |
  |                          | --- ICE Candidate -----> |
  |                          |                           |
  | <==== Direct Connection Established ==============> |
```

---

## Installation

### Clone Repository

```bash
git clone <repository-url>
cd project
```

### Backend Setup

```bash
cd backend
npm install
npm run dev
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

## Environment Variables

### Backend

Create a `.env` file:

```env
PORT=4000
CLIENT_URL=http://localhost:5173
```

### Frontend

Create a `.env` file:

```env
VITE_SOCKET_URL=http://localhost:4000
```

---

## Running the Application

Start backend:

```bash
cd backend
npm run dev
```

Start frontend:

```bash
cd frontend
npm run dev
```

Open:

```text
http://localhost:5173
```

---

## Testing

1. Open the application in Browser 1.
2. Select a file.
3. Create a room.
4. Copy the room link.
5. Open Browser 2.
6. Paste the room link.
7. Wait for peer connection.
8. Verify file transfer begins.
9. Verify automatic download.
10. Verify SHA-256 verification succeeds.

---
