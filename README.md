# Spring Boot Book Management API

A RESTful Book Management API built using Spring Boot. This project demonstrates CRUD operations and REST API development using in-memory data storage.

## Features

- Create a new book
- Retrieve all books
- Retrieve a book by ID
- Update book details
- Update book price
- Delete a book
- RESTful API design
- ResponseEntity based responses

## Technologies Used

- Java
- Spring Boot
- Spring Web
- Maven

## Project Structure

```text
src/main/java/org/example/bookapi
│
├── controller
│   └── BooksController.java
│
├── entity
│   └── Book.java
│
└── BookApiApplication.java
```

## API Endpoints

### Get All Books

```http
GET /books
```

### Get Book By ID

```http
GET /books/{id}
```

### Create Book

```http
POST /books
```

Sample Request Body:

```json
{
  "id": 101,
  "title": "Spring Boot in Action",
  "author": "Craig Walls",
  "price": 499.99
}
```

### Update Book

```http
PUT /books/{id}
```

### Update Book Price

```http
PATCH /books/{id}/price
```

Sample Request Body:

```json
599.99
```

### Delete Book

```http
DELETE /books/{id}
```

## Running the Application

Clone the repository:

```bash
git clone <repository-url>
```

Navigate to project directory:

```bash
cd spring-boot-book-management-api
```

Run the application:

```bash
mvn spring-boot:run
```

Server starts on:

```text
http://localhost:8080
```

## Example Workflow

1. Create a book using POST.
2. Retrieve all books using GET.
3. Retrieve a specific book using GET by ID.
4. Update details using PUT.
5. Update price using PATCH.
6. Delete book using DELETE.

## Author

Motilal Gupta
