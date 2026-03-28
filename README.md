<div align="center">

# NestJS + Supabase API Starter

A production-ready, scalable REST API boilerplate built with NestJS, Supabase, Prisma, and TypeScript.

[![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)](https://nestjs.com/)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/)

</div>

---

## Features

- **Modular Architecture** -- Clean separation of concerns with NestJS modules
- **Supabase Integration** -- Authentication and real-time capabilities via Supabase
- **Prisma ORM** -- Type-safe database access with migrations and seeding
- **JWT Authentication** -- Secure token-based auth with role-based access control (RBAC)
- **Swagger Documentation** -- Auto-generated interactive API docs
- **Docker Support** -- Containerized development and deployment
- **Structured Logging** -- Production-grade logging with Winston
- **Input Validation** -- Request validation with class-validator and class-transformer
- **Environment Configuration** -- Centralized config management with dotenv

## Architecture

```
Client Request
      |
      v
[ API Gateway / Swagger ]
      |
      v
[ Auth Guard (JWT) ]
      |
      v
[ Controller Layer ]
      |
      v
[ Service Layer ]
      |
      v
[ Prisma ORM ]
      |
      v
[ PostgreSQL / Supabase ]
```

## Project Structure

```
nestjs-supabase-api/
├── prisma/
│   └── schema.prisma          # Database schema and models
├── src/
│   ├── auth/
│   │   └── auth.module.ts     # Authentication module
│   ├── users/
│   │   └── users.module.ts    # Users module
│   ├── app.module.ts          # Root application module
│   └── main.ts                # Application entry point
├── .env.example               # Environment variable template
├── .gitignore                 # Git ignore rules
├── docker-compose.yml         # Docker services configuration
├── LICENSE                    # MIT License
├── package.json               # Dependencies and scripts
└── README.md                  # Project documentation
```

## Quick Start

### Prerequisites

- Node.js >= 18
- Docker and Docker Compose (optional)
- A Supabase project (free tier works)

### Installation

```bash
# Clone the repository
git clone https://github.com/hizouraiz/nestjs-supabase-api.git
cd nestjs-supabase-api

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env
# Edit .env with your Supabase credentials and database URL

# Generate Prisma client
npx prisma generate

# Run database migrations
npx prisma migrate dev

# Start the development server
npm run start:dev
```

### Using Docker

```bash
docker-compose up -d
```

The API will be available at `http://localhost:3000` and Swagger docs at `http://localhost:3000/api`.

## API Endpoints

| Method | Endpoint          | Description              | Auth Required |
| ------ | ----------------- | ------------------------ | ------------- |
| POST   | `/auth/register`  | Register a new user      | No            |
| POST   | `/auth/login`     | Authenticate and get JWT | No            |
| GET    | `/auth/profile`   | Get current user profile | Yes           |
| GET    | `/users`          | List all users           | Yes (Admin)   |
| GET    | `/users/:id`      | Get user by ID           | Yes           |
| PATCH  | `/users/:id`      | Update user              | Yes           |
| DELETE | `/users/:id`      | Delete user              | Yes (Admin)   |

## Environment Variables

| Variable         | Description                    | Default                |
| ---------------- | ------------------------------ | ---------------------- |
| `DATABASE_URL`   | PostgreSQL connection string   | --                     |
| `SUPABASE_URL`   | Supabase project URL           | --                     |
| `SUPABASE_KEY`   | Supabase anon/service key      | --                     |
| `JWT_SECRET`     | Secret for signing JWT tokens  | --                     |
| `PORT`           | Application port               | `3000`                 |

## Scripts

```bash
npm run start          # Start production server
npm run start:dev      # Start development server with hot reload
npm run start:debug    # Start with debugging enabled
npm run build          # Build for production
npm run test           # Run unit tests
npm run test:e2e       # Run end-to-end tests
npm run lint           # Lint source code
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Author

**Zouraiz Khan**

- GitHub: [github.com/hizouraiz](https://github.com/hizouraiz)
- LinkedIn: [linkedin.com/in/zouraizkhan](https://linkedin.com/in/zouraizkhan)
