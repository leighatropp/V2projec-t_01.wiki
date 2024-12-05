# API Documentation

## User Authentication
- **Description**: Users can create accounts, log in, log out, and maintain session persistence.
- **Backend Routes**:
  - `POST /api/session` - Log in
  - `DELETE /api/session` - Log out
  - `GET /api/session` - Restore session
- **Associated Models**:
  - `User`
- **API Example**:
  - **POST /api/session**
    - **Request Body**:
      ```json
      {
        "credential": "demo@example.com",
        "password": "password123"
      }
      ```
    - **Response**:
      ```json
      {
        "user": {
          "id": 1,
          "firstName": "Demo",
          "lastName": "User",
          "email": "demo@example.com",
          "username": "demo"
        }
      }
      ```
  - **DELETE /api/session**
    - **Request Body**: None.
    - **Response**:
      ```json
      {
        "message": "success"
      }
      ```
  - **GET /api/session**
    - **Request Body**: None.
    - **Response**:
      - **Logged In**:
        ```json
        {
          "user": {
            "id": 1,
            "firstName": "Demo",
            "lastName": "User",
            "email": "demo@example.com",
            "username": "demo"
          }
        }
        ```
      - **Not Logged In**:
        ```json
        {
          "user": null
        }
        ```

---

## Spot Management
- **Description**: Users can view and manage spots available for booking.
- **Backend Routes**:
  - `GET /api/spots` - Get all spots
  - `POST /api/spots` - Create a new spot
  - `PUT /api/spots/:spotId` - Update a spot
  - `DELETE /api/spots/:spotId` - Delete a spot
- **Associated Models**:
  - `Spot`
  - `SpotImage`
- **API Example**:
  - **GET /api/spots**
    - **Request Body**: None.
    - **Response**:
      ```json
      [
        {
          "id": 1,
          "name": "Beach House",
          "description": "A beautiful house by the beach",
          "price": 300
        },
        {
          "id": 2,
          "name": "Mountain Cabin",
          "description": "A cozy cabin in the mountains",
          "price": 200
        }
      ]
      ```
  - **POST /api/spots**
    - **Request Body**:
      ```json
      {
        "name": "Lake House",
        "description": "Beautiful house by the lake",
        "price": 250
      }
      ```
    - **Response**:
      ```json
      {
        "id": 3,
        "name": "Lake House",
        "description": "Beautiful house by the lake",
        "price": 250
      }
      ```
  - **PUT /api/spots/:spotId**
    - **Request Body**:
      ```json
      {
        "name": "Updated Beach House",
        "description": "An updated description",
        "price": 350
      }
      ```
    - **Response**:
      ```json
      {
        "id": 1,
        "name": "Updated Beach House",
        "description": "An updated description",
        "price": 350
      }
      ```
  - **DELETE /api/spots/:spotId**
    - **Request Body**: None.
    - **Response**:
      ```json
      {
        "message": "Spot deleted successfully"
      }
      ```

---

## Reviews
- **Description**: Users can leave reviews for spots and delete their own reviews.
- **Backend Routes**:
  - `POST /api/reviews/:spotId` - Add a review for a spot
  - `DELETE /api/reviews/:reviewId` - Delete a review
- **Associated Models**:
  - `Review`
- **API Example**:
  - **POST /api/reviews/:spotId**
    - **Request Body**:
      ```json
      {
        "reviewText": "Amazing place!",
        "rating": 5
      }
      ```
    - **Response**:
      ```json
      {
        "id": 1,
        "spotId": 1,
        "reviewText": "Amazing place!",
        "rating": 5
      }
      ```
  - **DELETE /api/reviews/:reviewId**
    - **Request Body**: None.
    - **Response**:
      ```json
      {
        "message": "Review deleted successfully"
      }
      ```

---

