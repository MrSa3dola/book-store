# book-store
# Go Fiber Book Store API

A high-performance CRUD REST API built with **Golang**, **Fiber**, and **GORM**, utilizing **PostgreSQL** as the primary data store.

## 🚀 Features
- **Fast Routing**: Built on the Fiber framework (inspired by Express.js).
- **ORM Integration**: Uses GORM for type-safe database interactions and auto-migrations.
- **Dockerized**: Fully orchestrated environment using Docker Compose.
- **Clean Architecture**: Separation of concerns between models, storage, and handlers.

## 🛠 Project Structure
```text
.
├── models/
│   └── books.go      # GORM schemas and migrations
├── storage/
│   └── postgres.go   # Database connection logic
├── .env              # Environment variables
├── docker-compose.yml # Container orchestration
├── main.go           # Server entry point and routes
└── README.md
```

## ⚙️ Getting Started
1) Prerequisites
- Go (v1.22+)
- Docker & Docker Compose
2) Environment Setup
Create a .env file in the root directory (already included in your local setup):
```bash DB_HOST=localhost
DB_PORT=5432
DB_USER=
DB_PASSWORD=
DB_NAME=fiber_demo
DB_SSLMODE=disable
```
3) Spin up the Database
Use Docker Compose to start the PostgreSQL container:
```bash
docker-compose up -d
```
4) Run the Server
Install dependencies and start the Go application:

```bash 
go mod tidy
go run main.go
```
The server will be running at
```bash
http://localhost:8080
``` 
## API Endpoints
- POST: /api/create_books 'Add a new book to the store'
- GET	/api/books	Retrieve all books
- GET	/api/get_books/:id	Get a specific book by ID
- DELETE	/api/delete_book/:id	Remove a book from the store
## Sample Request (Create Book)
```bash
curl -X POST http://localhost:8080/api/create_books \
  -H "Content-Type: application/json" \
  -d '{"author": "J.K. Rowling", "title": "Harry Potter", "publisher": "Bloomsbury"}'
```