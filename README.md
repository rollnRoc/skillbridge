# SkillBridge

An AI-powered test and assessment platform. Companies and individuals can create tests, share them with candidates and review the results.

> This repository holds an earlier version of SkillBridge. The live product at https://skillbridge.com.tr has since moved to a different codebase, which is private.

## Features

- Role-based access with JWT authentication
- Test and question management, including a test library
- Exams opened through a share link, and candidate invitations
- Test sessions, answers and evaluations
- Document upload and AI-assisted processing with the Anthropic API
- Credit tracking and admin panels for companies, users and job taxonomy

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | Next.js, React, TypeScript |
| API | Node.js, Express, TypeScript |
| Database | Microsoft SQL Server with Prisma |
| AI | Anthropic SDK |
| Monorepo | Nx |

## Project structure

```
apps/api       Express API (routes, controllers, services, middleware)
apps/web       Next.js frontend
apps/api-e2e   End-to-end tests for the API
libs/          Shared code (database client, shared types)
prisma/        Database schema and seed script
```

## Getting started

You need Node.js and a SQL Server database.

1. Install the dependencies:

   ```bash
   npm install
   ```

2. Copy `.env.example` to `.env` and set at least `DATABASE_URL`, `JWT_SECRET` and `ANTHROPIC_API_KEY`.

3. Prepare the database:

   ```bash
   npm run db:generate
   npm run db:push
   npm run db:seed
   ```

4. Start the API and the web app in two terminals:

   ```bash
   npm run dev:api
   npm run dev:web
   ```

## Tests

```bash
npm run test
npm run test:e2e
```
