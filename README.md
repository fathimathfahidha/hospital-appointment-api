# Hospital Appointment API

A Node.js + TypeScript + Prisma CRUD module for a hospital appointment system.

## Features

- Patient CRUD operations
- Doctor CRUD operations
- Appointment CRUD operations
- Relational queries using `connect` and `include`
- PostgreSQL database integration
- Prisma seed script
- TypeScript test script

## Run

```bash
npx prisma db seed
npx ts-node src/test.ts