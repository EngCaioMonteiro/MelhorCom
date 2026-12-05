# MelhorCom — User Management API

A REST API for user management built with NestJS and TypeScript, backed by PostgreSQL (TypeORM). It was created as a hands-on project to practice a modular NestJS architecture — modules, services, repositories, DTO validation and Swagger documentation — with Docker Compose for a one-command local setup.

## Stack

- NestJS 10 + TypeScript
- TypeORM + PostgreSQL 13
- class-validator / class-transformer (DTO validation)
- Swagger (OpenAPI) — interactive docs at `/api`
- Jest + Supertest (unit and e2e tests)
- Docker / Docker Compose

## Endpoints

| Method | Route          | Description                              |
| ------ | -------------- | ---------------------------------------- |
| GET    | `/`            | Health check — returns `Tudo certo!!!`   |
| GET    | `/users`       | List all users                           |
| POST   | `/users`       | Create a new user                        |
| PUT    | `/users/:id`   | Update an existing user (404 if missing) |
| DELETE | `/users/:id`   | Delete a user (404 if missing)           |

User fields: `id`, `name`, `email`, `password`.

Swagger UI: http://localhost:3000/api

## How to run

Prerequisites: Node.js 20+ and npm — or Docker + Docker Compose.

```bash
# install dependencies
npm install

# development (watch mode)
npm run start:dev

# production build
npm run build
npm run start:prod
```

With Docker (API + PostgreSQL together):

```bash
docker compose up --build
```

The API listens on http://localhost:3000. The database connection is configured in `src/app.module.ts` (host `db`, database `nestjs`).

## Tests

```bash
npm run test        # unit tests
npm run test:e2e    # e2e tests
npm run test:cov    # coverage
```

## Project structure

```
src/
  main.ts              # bootstrap, global ValidationPipe, Swagger setup
  app.module.ts        # TypeORM (PostgreSQL) + UserModule
  app.controller.ts    # GET / health check
  user/
    user.controller.ts # CRUD endpoints under /users
    user.service.ts    # business logic + NotFound handling
    user.entity.ts     # User entity (id, name, email, password)
    user.repository.ts
    dto/               # CreateUserDto / UpdateUserDto
    *.spec.ts          # unit tests
```

## Status and next steps

Working CRUD API with validation, Swagger docs, tests and Docker setup. Next steps: hash passwords before storing them, add authentication (e.g. JWT), and move the database credentials to environment-based configuration.

## License

MIT — see [LICENSE](LICENSE).
