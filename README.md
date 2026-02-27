# Auth System Backend

NestJS backend for JWT authentication and role-based authorization using PostgreSQL + TypeORM.

## Features

- User signup with hashed password (`bcrypt`)
- Login with JWT access token
- JWT-protected profile endpoint
- Role-protected admin endpoint (`admin` role)
- CORS enabled for localhost frontend development
- Global request validation

## Stack

- NestJS 11
- TypeORM 0.3 + PostgreSQL
- Passport JWT (`@nestjs/passport`, `passport-jwt`)
- `@nestjs/config` for environment configuration
- `class-validator` + global `ValidationPipe`
- Swagger (`/api`)

## Project Structure

```text
src/
  app.module.ts                        # Root module and DB connection
  main.ts                              # App bootstrap, CORS, validation, Swagger
  config/
    config.ts                          # Static TypeORM config (currently unused by AppModule)
  common/
    filters/
      response.interceptor.ts          # Success response wrapper (currently unused by main.ts)
    interceptors/
      http-exception.filter.ts         # handle the global exception (currently unused by main.ts)

  auth/
    auth.controller.ts                 # /auth routes
    auth.service.ts                    # register, login, validateUser
    auth.module.ts                     # JWT + Passport setup
    jwt.strategy.ts                    # JWT validation and user attachment
    jwt-auth.guard.ts                  # Guard for authenticated routes
    role/
      role.enum.ts                     # Role values: admin, user
      roles.decorator.ts               # @Roles(...)
      roles.guard.ts                   # Role authorization guard
    dto/
      register.dto.ts
      login.dto.ts

  users/
    users.module.ts
    users.service.ts                   # DB operations for users
    users.controller.ts                # currently empty
    entities/
      user.entity.ts                   # User table
```

## Environment Variables

Create `.env` in project root:

```env
PORT=3000
MODE=DEV
RUN_MIGRATIONS=true

DB_HOST=127.0.0.1
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=postgres
DB_NAME=auth_system

JWT_SECRET=my_super_secret_key
JWT_EXPIRES_IN=1h
```

## Installation

```bash
npm install
```

## Run

```bash
# development (watch)
npm run start:dev

# normal
npm run start

# production
npm run build
npm run start:prod
```

Default URL: `http://localhost:3000`  
Swagger UI: `http://localhost:3000/api`

## Database Notes

`TypeOrmModule.forRootAsync` in `AppModule` reads DB config from `.env`.

Current behavior:

- `synchronize: true`
- `autoLoadEntities: true`

This is good for local development. Disable `synchronize` and use migrations for production.

## Authentication and Authorization Flow

1. `POST /auth/signup`
2. Password is hashed (`bcrypt.hash(password, 10)`).
3. User is stored in PostgreSQL.
4. JWT is issued with payload: `sub`, `email`, `role`.
5. Client sends `Authorization: Bearer <token>`.
6. `JwtStrategy` validates token and attaches user to `req.user`.
7. Admin-only routes use `RolesGuard` + `@Roles(Role.ADMIN)`.

## API Endpoints

Base URL: `http://localhost:3000`

### Signup

- Method: `POST`
- Path: `/auth/signup`

Request body:

```json
{
  "email": "admin@example.com",
  "password": "password123",
  "name": "Admin User",
  "role": "admin"
}
```

Validation:

- `email`: valid email
- `password`: minimum 6 chars
- `name`: required
- `role`: optional (`admin` or `user`)

Response includes `access_token` and user data (without password).

### Login

- Method: `POST`
- Path: `/auth/login`

Request body:

```json
{
  "email": "admin@example.com",
  "password": "password123"
}
```

Response includes `access_token`.

### Profile (JWT required)

- Method: `GET`
- Path: `/auth/profile`
- Header: `Authorization: Bearer <access_token>`

Returns authenticated user object from `req.user`.

### Logout (JWT required)

- Method: `POST`
- Path: `/auth/logout`

Currently returns a success message only (no token invalidation/blacklist).

### Admin Dashboard (JWT + role required)

- Method: `GET`
- Path: `/auth/dashboard`
- Guards: `JwtAuthGuard`, `RolesGuard`
- Required role: `admin`

## Validation

Global `ValidationPipe` is enabled with:

- `whitelist: true`
- `forbidNonWhitelisted: true`
- `transform: true`

So unknown fields are rejected and DTO rules are enforced.

## Common Layer

### `src/common/filters/response.interceptor.ts`

Provides `ResponseInterceptor` that wraps successful responses as:

```json
{
  "success": true,
  "message": "Request successful",
  "data": {}
}
```

Behavior:

- Uses `data.message` when present.
- Falls back to `"Request successful"`.
- Uses `data.data` when present, otherwise raw response data.

### `src/common/interceptors/http-exception.filter.ts`

Current file content is the same `ResponseInterceptor` implementation (not an HTTP exception filter yet).

### Registration Status

`main.ts` currently does **not** register global interceptors/filters from `src/common`.

If you want global response wrapping, add:

```ts
import { ResponseInterceptor } from './common/filters/response.interceptor';

app.useGlobalInterceptors(new ResponseInterceptor());
```

## CORS Policy

Allowed origins:

- `http://localhost:<any-port>`
- `http://127.0.0.1:<any-port>`

Credentials are enabled and `Authorization` header is allowed.

## User Entity

`User` fields:

- `id` (primary, auto-generated)
- `email` (unique)
- `password`
- `name`
- `role` (default: `user`)

## Scripts

```bash
npm run build
npm run start
npm run start:dev
npm run start:prod
npm run lint
npm run test
npm run test:e2e
npm run test:cov
```

## Example cURL

Signup:

```bash
curl -X POST http://localhost:3000/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"password123","name":"Test User"}'
```

Login:

```bash
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"password123"}'
```

Profile:

```bash
curl -X GET http://localhost:3000/auth/profile \
  -H "Authorization: Bearer <access_token>"
```

## Current Limitations

- `users.controller.ts` has no user CRUD endpoints yet.
- Logout is stateless and does not invalidate existing JWTs.
- No refresh token flow.
- No DB migrations configured yet.
- No login rate limiting/brute-force protection.
- `http-exception.filter.ts` is not implemented as an exception filter yet.

## License

UNLICENSED (as defined in `package.json`).

## This needs improvement (I will add it in the future)

Hide it in main.ts as the frontend build is already tested without this implementation.

response.interceptor.ts    Hide in main.ts because frontend build tested already

http-exception.filter.ts   Hide in main.ts because frontend build tested already
