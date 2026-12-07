# Library Management API

A small REST API for managing a library's books: create, read, update, delete and search. Data is stored in a JSON file, so there is no database to set up.

**API docs (Swagger):** served at `/api-docs` when the server is running.

## Features
- Full CRUD for books
- Search books with `GET /books/search`
- Request validation with Joi
- Swagger documentation generated with swagger-autogen
- CORS enabled

## Tech stack
Node.js, Express 5, Joi, Swagger UI, JSON file storage

## Getting started
```bash
git clone https://github.com/JE-library/je-library-backend.git
cd je-library-backend
npm install
npm start
```
The server runs on port 5000. Open http://localhost:5000/api-docs for the interactive docs.

## Endpoints
| Method | Path | Description |
|---|---|---|
| GET | `/books` | List all books |
| GET | `/books/search` | Search books |
| GET | `/books/:id` | Get one book |
| POST | `/books` | Add a book |
| PUT | `/books/:id` | Update a book |
| DELETE | `/books/:id` | Delete a book |

## Project structure
```
data/      books.json (storage)
routes/    book routes
utils/     file read and write helpers
```