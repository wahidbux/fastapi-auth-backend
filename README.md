# FastAPI Authentication System

A beginner-friendly project demonstrating the fundamentals of user authentication in FastAPI with PostgreSQL. This repository covers essential backend security concepts including password hashing, JWT-based sessions, token blacklisting, and protected routes.

## Features

* User Registration & Login
* Password hashing with bcrypt
* JWT token-based authentication
* Real logout via token blacklisting
* Protected routes with Dependency Injection
* Request validation with Pydantic
* PostgreSQL database integration
* Interactive API documentation (Swagger UI & ReDoc)

## Tech Stack

* Python 3
* FastAPI
* SQLAlchemy
* PostgreSQL
* bcrypt
* python-jose
* Pydantic
* Uvicorn

## Installation

Clone the repository and install the dependencies:

```bash
git clone https://github.com/YOUR_USERNAME/fastapi-auth.git
cd fastapi-auth
pip install -r requirements.txt
```

Set up environment variables:

```
DATABASE_URL=postgresql://postgres:yourpassword@localhost:5432/authdb
SECRET_KEY=your-secret-key-here
```
> Generate a secret key: `openssl rand -hex 32`

Run the application:

```bash
uvicorn main:app --reload
```

Open your browser:

* API: http://127.0.0.1:8000
* Swagger UI: http://127.0.0.1:8000/docs
* ReDoc: http://127.0.0.1:8000/redoc

## Endpoints

| Method | Endpoint | Description |
|---|---|---|---|
| POST | `/register` | Create a new account |
| POST | `/login` | Login and receive a JWT token |
| GET | `/users/me` | Get current user profile |
| POST | `/logout` | Invalidate current token |

## Topics Covered

* FastAPI project structure
* Password hashing with bcrypt
* JWT creation & verification
* Token blacklisting for real logout
* Protected routes & Dependency Injection
* SQLAlchemy ORM & PostgreSQL integration
* Request validation with Pydantic
* Exception handling

## Purpose
This project was built to strengthen my backend development skills and gain hands-on experience with API security, authentication flows, and modern backend development with FastAPI.