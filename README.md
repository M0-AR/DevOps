# BookUs - Booking Service

![BookUs Logo](https://i.imgur.com/QV0Ev4w.png)

## Introduction

BookUs is a modern, user-friendly booking service that allows users to seamlessly schedule appointments and manage their bookings. This application is designed to be intuitive for all users, regardless of technical expertise, while providing a powerful and scalable backend for developers.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Usage](#usage)
- [API Documentation](#api-documentation)
- [License](#license)
- [Contact](#contact)

## Features

- User registration and login
- View available services
- Book appointments
- View and manage existing bookings
- ... and more!

## Tech Stack

### Frontend

- React.js
- Tailwind CSS

### Backend

- Go (Golang)
- Echo Framework
- MongoDB

## Architecture

The application is built with a modern microservices architecture, featuring a React frontend that communicates with a Go backend via a REST API. The backend, in turn, connects to a MongoDB database for data persistence.

## Getting Started

### Prerequisites

- Node.js and npm
- Go
- Docker (for MongoDB)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/M0-AR/react-frontend.git
   git clone https://github.com/M0-AR/golangBackend.git
   ```
2. **Frontend:**
   ```bash
   cd react-frontend
   npm install
   npm start
   ```
3. **Backend:**
   ```bash
   cd golangBackend
   go mod tidy
   go run main.go
   ```

## Usage

Once the application is running, you can access it at `http://localhost:3000`.

## API Documentation

The backend exposes a RESTful API. The main endpoints are:

- `POST /signup`: Register a new user
- `POST /login`: Log in an existing user
- `GET /services`: Get a list of available services
- `POST /bookings`: Create a new booking
- `GET /bookings`: Get a list of a user's bookings

## License

This project is licensed under the MIT License.

## Contact

For any questions or feedback, please open an issue on GitHub.
