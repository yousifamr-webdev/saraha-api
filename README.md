# Sara7a App

Anonymous messaging backend API built with Express 5, MongoDB, and Redis.

![Node.js](https://img.shields.io/badge/Node.js-ESM-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-5-DC382D?style=flat-square&logo=redis&logoColor=white)

## Features

- User registration, login, Google OAuth, OTP email verification, and access/refresh JWTs
- Anonymous message sending and inbox management
- Security hardening with Helmet, CORS, rate limiting, Joi validation, Argon2/bcrypt, and CryptoJS

## Structure

```text
src/
├── DB/                # Mongoose models (user, message), repository, Redis service
├── Middleware/        # Authentication, authorization, Joi validation
├── Modules/           # Auth, User, Message (controller, service, validation)
├── Utils/             # Email, multer, OTP, response, security helpers
├── app.controller.js  # Express app setup
└── main.js            # Entry point
```

## Setup

```bash
npm install
cp config/.env.example config/.env
npm run dev
```
