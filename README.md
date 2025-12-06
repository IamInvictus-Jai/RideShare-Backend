# 🚖 Ride Sharing Backend

A lightweight Ride Sharing backend system built with **Spring Boot**, **MongoDB Atlas**, and **JWT Authentication**. This project implements role-based authorization, DTO validation, and global exception handling to ensure a secure and robust application.

## Features

- **User Registration & Login** with JWT-based authentication
- **Ride Management**:
  - Users can create ride requests
  - Drivers can view and accept pending ride requests
  - Both users and drivers can complete rides
- **Clean Architecture**:
  - Service and Repository layers for better separation of concerns
- **Global Exception Handling** for consistent error responses

## Project Structure

The source code is organized as follows:

```
src/main/java/org/example/rideshare/
│
├── controller/
│     ├── AuthController.java         # Handles authentication endpoints
│     ├── RideController.java         # Manages user ride-related endpoints
│     └── DriverRideController.java   # Manages driver ride-related endpoints
│
├── service/
│     ├── AuthService.java            # Handles authentication logic
│     └── RideService.java            # Handles ride-related business logic
│
├── repository/
│     ├── UserRepository.java         # Manages user database operations
│     └── RideRepository.java         # Manages ride database operations
│
├── model/
│     ├── User.java                   # Represents the User entity
│     └── Ride.java                   # Represents the Ride entity
│
├── dto/
│     ├── RegisterRequest.java        # DTO for user registration
│     ├── LoginRequest.java           # DTO for user login
│     ├── AuthResponse.java           # DTO for authentication response
│     ├── CreateRideRequest.java      # DTO for creating a ride request
│     └── RideResponse.java           # DTO for ride response
│
├── config/
│     ├── SecurityConfig.java         # Configures Spring Security
│     ├── JwtUtil.java                # Utility for JWT operations
│     ├── JwtAuthenticationFilter.java # JWT filter for request validation
│     └── CustomUserDetailsService.java # Custom user details service
│
├── exception/
│     ├── GlobalExceptionHandler.java # Handles global exceptions
│     ├── NotFoundException.java      # Custom exception for not found errors
│     └── BadRequestException.java    # Custom exception for bad requests
│
└── util/
      └── RideStatus.java             # Enum for ride status
```

## Technologies Used

- **Java 17**
- **Spring Boot 3.4.12**
- **Spring Security**
- **JWT** (jjwt 0.11.5)
- **MongoDB Atlas**
- **Jakarta Validation**
- **Lombok** (optional)

## API Overview

This backend provides a comprehensive set of REST APIs for user and driver interactions, secured with JWT authentication. Key endpoints include:

### Authentication

- **Register**: `/api/auth/register`
- **Login**: `/api/auth/login`

### User Operations

- **Create Ride Request**: `/api/v1/rides`
- **View Ride History**: `/api/v1/user/rides`
- **Complete Ride**: `/api/v1/rides/{rideId}/complete`

### Driver Operations

- **View Pending Requests**: `/api/v1/driver/rides/requests`
- **Accept Ride**: `/api/v1/driver/rides/{rideId}/accept`
- **Complete Ride**: `/api/v1/rides/{rideId}/complete`

All endpoints require a valid JWT token in the `Authorization: Bearer <token>` header.

## Setup Instructions

1. Clone the repository:
   ```bash
   git clone <repository-url>
   ```
2. Configure your MongoDB Atlas credentials in `application.properties`.
3. Run the application:
   ```bash
   ./mvnw spring-boot:run
   ```

This backend is designed to provide a secure and efficient ride-sharing experience with clear role-based functionality for users and drivers.
