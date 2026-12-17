# Sara7a App

Anonymous messaging backend API built with Express 5, Mongoose, Redis, and dual-mode deployment support (Node server & serverless).

![Node.js](https://img.shields.io/badge/Node.js-ESM-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-5-DC382D?style=flat-square&logo=redis&logoColor=white)

## Architecture

- **Bootstrap (`src/main.js` -> `src/app.controller.js`)**:
  - Connects to MongoDB (`connectDB`) and Redis (`testRedisConnection`) — in serverless mode (`isServerless`), DB/Redis connection errors are logged rather than crashing startup.
  - Serves local uploads statically at `/uploads`, mounts `/auth`, `/user`, `/message`, rejects unknown routes with `NotFoundException`, and handles errors via `globalErrorHandler`.
- **Security & Rate Limiting**:
  - `helmet`, `cors`, `joi` validation middleware (`src/Middleware/validation.middleware.js`), Argon2 & bcrypt password hashing, and CryptoJS encryption.
  - **GeoIP + Redis Rate Limiter**: Uses `geoip-lite` + custom Redis store (`redisMethods.incr` / `setExpire` with 60s window) keyed by `${ip}-${req.path}`, allowing 6 req/min for `EG` traffic and 3 req/min otherwise.
- **Auth & 2-Step Verification**:
  - Supports email/password signup + OTP verification, Google OAuth (`google-auth-library`), access/refresh JWTs (separate `User` and `Admin` signatures), and optional 2-step login verification.

## API Surface

- **Auth (`/auth`)**:
  - `POST /signup`, `POST /signup/gmail`, `POST /login`, `POST /login-confirmTwoStep`, `POST /logout`
  - `POST /verify-email`, `POST /verify-email-resendOtp`
  - `POST /forget-password`, `POST /forget-password-resend`, `POST /verify-forget-password`, `POST /reset-password`
  - `PATCH /update-password`, `POST /enable-twoStepVerification`, `POST /verify-twoStepVerification`
- **User (`/user`)**:
  - `GET /:userId`, `GET /share-profile/:profileId`, `POST /renew-token`
  - `POST /upload-mainPic`, `POST /upload-coverPics`, `DELETE /delete-pfp`
- **Message (`/message`)**:
  - `POST /send/:receiverId`, `GET /all-messages` *(auth)*, `GET /:messageId`, `DELETE /:messageId`

## Structure

```text
├── api/               # Serverless handler entry
├── config/            # .env.example & environment config
└── src/
    ├── DB/            # MongoDB & Redis connections, database.repository.js, Models (user, message)
    ├── Middleware/    # authentication, authorization, validation
    ├── Modules/       # Auth, User, Message (controller, service, validation)
    ├── Utils/         # email, enums, multer, OTP, response, security
    ├── app.controller.js
    └── main.js
```

## Environment & Run

Copy `config/.env.example` to `config/.env`:

```env
PORT=3000
DB_URI=
SALT=12
ENCRYPTION_KEY=
TOKEN_SIGNATURE_User_ACCESS=
TOKEN_SIGNATURE_Admin_ACCESS=
TOKEN_SIGNATURE_User_REFRESH=
TOKEN_SIGNATURE_Admin_REFRESH=
GOOGLE_CLIENT_ID=
EMAIL_USER=
EMAIL_PASS=
```

```bash
npm install
npm run dev    # node --watch ./src/main.js
```
