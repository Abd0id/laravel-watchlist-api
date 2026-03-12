# 🎬 WatchList API

A secure REST API for managing a personal movie watchlist built with Laravel.  
Users can register, authenticate, add movies, and organize them into custom lists.

This project demonstrates authentication, REST API design, and access control using Laravel Sanctum.

---

## 🚀 Features

### Authentication
Authentication is handled using Laravel Sanctum.

Endpoints:

POST /api/register  
POST /api/login  
POST /api/logout  
GET /api/user

---

### Movies Management

Users can manage their personal movie watchlist.

POST /api/movies → Add a new movie  
GET /api/movies → Get all user movies  
GET /api/movies/{id} → Get a specific movie  
PUT /api/movies/{id} → Update a movie  
DELETE /api/movies/{id} → Delete a movie  

---

### Lists Management

Users can organize movies into custom lists.

Examples:  
- Watch Later      laravel-watchlist-api


- Favorites  
- Already Watched  

Endpoints:

POST /api/lists → Create a list  
GET /api/lists → Get all lists  
GET /api/lists/{id} → Get a specific list  
PUT /api/lists/{id} → Update a list  
DELETE /api/lists/{id} → Delete a list  
POST /api/lists/{id}/movies → Add movies to a list  

---

## 🔒 Security

Access control is implemented using Laravel Policies.

Each user can only:

- view their own movies
- modify their own movies
- manage their own lists

Unauthorized access is automatically blocked.

Authentication tokens are issued via Laravel Sanctum.

---

## 🧪 API Testing

The API can be tested using Postman.

Example workflow:

1. Register a user
2. Login to receive a token
3. Use the token in the Authorization header
4. Access protected routes

Example header:

Authorization: Bearer {token}

---

## 📚 API Documentation

API documentation is available using:

- Swagger  
or  
- API Blueprint  

The documentation includes:

- endpoints
- request parameters
- response formats
- error responses

---

## 🛠 Technologies Used

- PHP
- Laravel
- Laravel Sanctum
- MySQL
- Postman
- Swagger / API Blueprint

---

## 🗄 Database Structure

Main tables:

users  
movies  
lists  
list_movie (pivot table)

Relationships:

User  
- hasMany Movies  
- hasMany Lists  

Movie  
- belongsTo User  
- belongsToMany Lists  

List  
- belongsTo User  
- belongsToMany Movies  

---

## ⚙ Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/watchlist-api-laravel.git
````

Install dependencies:

```bash
composer install
```

Create environment file:

```bash
cp .env.example .env
```

Generate application key:

```bash
php artisan key:generate
```

Run migrations:

```bash
php artisan migrate
```

Start the development server:

```bash
php artisan serve
```

---

## 🎯 Project Goal

This project was developed as part of a training exercise to practice:

* REST API development
* authentication with Sanctum
* CRUD operations
* access control using policies
* API testing and documentation

---

## 👨‍💻 Author

Abd0id

```

