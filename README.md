# Lab Authentication API

## Description
This project implements a basic authentication system using Express.js, MySQL, and JWT. It provides routes for signup, login, logout, and a protected profile endpoint. The system ensures secure handling of user data through password hashing and token-based authentication, with all endpoints tested in Postman.
## Author
Rainiel Rellosa

## Tech Stack
- Express.js
- MySQL
- JWT
- Bcrypt
- Postman

## Features
- Signup: Hashes and stores passwords
- Login: Issues signed JWT
- Logout: Ends session (handled client-side)
- Profile: Accessible only with valid JWT

## Installation
1. Install required packages:
npm init -y
npm install express mysql2 jsonwebtoken bcrypt dotenv
2. Set up MySQL database.
3. Configure .env variables (DB, JWT).