# Zoo: NestJS Fundamentals

![NestJS](https://img.shields.io/badge/NestJS-11-E0234E?logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-tested-C21325?logo=jest&logoColor=white)

A small NestJS practice API for learning the framework's core building blocks: **modules, controllers, services and dependency injection**. Each animal is its own feature module.

## What it covers

- Feature modules (`CatModule`, `DogModule`) registered in the root `AppModule`
- Controllers with route decorators: `@Get`, `@Post`
- Reading **route params** (`@Param`), **query strings** (`@Query`) and **request bodies** (`@Body`)
- Services injected into controllers through constructor injection
- Unit and e2e test setup with Jest and Supertest

## Endpoints

| Method | Route | Description |
| --- | --- | --- |
| GET | `/` | App greeting |
| GET | `/detail` | App details |
| GET | `/cat` | Cat says hello |
| GET | `/cat/greet` | Cat introduces itself |
| GET | `/dog` | Dog says hello |
| GET | `/dog/greet/:id?name=` | Dog greeting using a route param and a query param |
| POST | `/dog/edit` | Accepts a JSON body |

## Project structure

```
src/
  main.ts            # Bootstrap (PORT or 3000)
  app.module.ts      # Root module
  cat/               # cat.module / cat.controller / cat.service
  dog/               # dog.module / dog.controller / dog.service
test/                # e2e tests
```

## Run it

```bash
npm install
npm run start:dev    # http://localhost:3000
```

```bash
npm test             # unit tests
npm run test:e2e     # e2e tests
```
