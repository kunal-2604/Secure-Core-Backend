# SecureCore Backend

SecureCore Backend is an Express-based Node.js API server with WebSocket support for encrypted room messaging, secure file upload/download, and one-time file drop sessions. It uses Redis for room/session state and can optionally store encrypted files in AWS S3.

## Features

- REST API for room creation, joining, metadata lookup, message retrieval, and room burn
- WebSocket relay server for encrypted message broadcasting inside rooms
- File upload/download support with Redis metadata and optional AWS S3 storage
- One-time file drop session flow with validation and expiry cleanup
- Periodic cleanup of expired room and file drop data
- Health check endpoint for uptime verification

## Getting Started

### Prerequisites

- Node.js 18+ (or compatible modern Node version)
- Redis access (Upstash or other compatible Redis URL)
- Optional AWS S3 bucket for file storage

### Install dependencies

```bash
npm install
```

### Environment Variables

Create a `.env` file in the project root and provide values for the following variables:

```env
PORT=3000
REDIS_URL=your_redis_connection_string

AWS_ACCESS_KEY_ID=your_aws_access_key_id
AWS_SECRET_ACCESS_KEY=your_aws_secret_access_key
AWS_REGION=your_aws_region
S3_BUCKET_NAME=your_s3_bucket_name
```

Notes:
- `REDIS_URL` is required for room/session persistence.
- AWS variables are optional if you only need WebSocket and room metadata features.
- If S3 is not configured, file upload/download endpoints will return `FILE_STORAGE_NOT_CONFIGURED`.

### Run the server

```bash
npm start
```

For development with auto-reload:

```bash
npm run dev
```

## API Routes

### Health check

- `GET /ping`
- Response: `{ status: "ok", timestamp: <ms> }`

### Room management

- `POST /room/create`
  - Creates a room with TTL and encrypted metadata.
  - Body: `{ room_hash, room_code, room_salt, expiry, is_group, creator_id }`
  - Response: `{ success: true, room_hash, room_salt, expiry }`

- `POST /room/join`
  - Joins a room using a 6-digit code.
  - Body: `{ code }`
  - Response: room metadata and expiry information.

- `POST /room/info`
  - Retrieves room metadata by hash.
  - Body: `{ room_hash }`

- `POST /room/messages`
  - Fetches paginated encrypted messages for a room.
  - Body: `{ room_hash, page, limit }`

- `POST /room/burn`
  - Deletes room state, messages, and room files.
  - Body: `{ room_hash, creator_id }`

### File management

- `POST /file/upload`
  - Uploads an encrypted file to S3 and stores metadata in Redis.
  - Form data fields: `roomHash`, `hmac`, `iv`, `authTag`, `fileName`, `fileSize`, plus file field `file`
  - Response: `{ success: true, fileId, message }`

- `GET /file/:fileId`
  - Downloads an encrypted file by ID.
  - Query string: `roomHash`

### File drop sessions

- `POST /file-drop/create`
  - Creates a one-time file drop session.
  - Body: `{ dropHash, duration }`

- `POST /file-drop/upload`
  - Uploads an encrypted file to a drop session.
  - Uses `multipart/form-data` with fields: `dropHash`, `hmac`, `iv`, `authTag`, `fileName`, `fileSize`, `file`

- `POST /file-drop/validate`
  - Validates a drop code and checks file availability.
  - Body: `{ dropHash }`

- `GET /file-drop/:fileId`
  - Downloads a drop file one time only.
  - Query string: `dropHash`

- `POST /file-drop/admin/cleanup`
  - Manually triggers cleanup of expired file drops.

## WebSocket Usage

The server accepts WebSocket connections on the same port as the HTTP API. It relays encrypted room messages and manages clients by room hash.

WebSocket message types include:
- `join_room` to join a room
- `image` / `file` to broadcast an encrypted attachment message
- `delete_message` to broadcast a delete event
- encrypted payload with `ciphertext`, `iv`, `authTag`, `hmac`, and `senderId`

The backend does not decrypt message payloads.

## Notes

- Room state and messages are stored in Redis.
- The backend validates cryptographic parameters and room existence, but does not perform decryption.
- Periodic cleanup routines run to remove expired S3-backed room files.

## Project Structure

- `index.js` — application entry point and WebSocket server
- `routes/` — Express route definitions
- `controllers/` — request handlers and business logic
- `crypto/` — helper modules for HMAC, HKDF, AES, hashing
- `redis/` — Redis client configuration
- `utils/` — validation and TTL helpers

## License

This project is released under the `ISC` license.
