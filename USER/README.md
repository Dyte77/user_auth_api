# User Authentication API

A production-ready RESTful API for user registration, authentication, and management built with FastAPI.

## Features

- ✅ User registration and login
- ✅ JWT token-based authentication
- ✅ Role-based access control (Admin/User)
- ✅ Full CRUD operations for users
- ✅ Password hashing with Werkzeug (PBKDF2:SHA256)
- ✅ Input validation with Pydantic
- ✅ Interactive API documentation (Swagger/ReDoc)
- ✅ SQLite database (configurable)
- ✅ Comprehensive error handling

## Tech Stack

- **Framework**: FastAPI 0.104.1
- **Database**: SQLite with SQLAlchemy ORM
- **Authentication**: JWT with python-jose
- **Password Hashing**: Werkzeug PBKDF2:SHA256
- **Validation**: Pydantic 2.5.0
- **Server**: Uvicorn

## Installation

### Prerequisites
- Python 3.4or higher
- pip package manager

### Setup

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/user-authentication-api.git
cd user-authentication-api