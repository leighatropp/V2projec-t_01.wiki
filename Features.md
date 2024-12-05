# Features

## User Authentication
- **Description**: Allows users to create an account, log in, log out, and stay logged in between sessions.
- **Routes**:
  - `POST /api/session`: Log in.
  - `DELETE /api/session`: Log out.
  - `GET /api/session`: Restore session.

## Spot Management
- **Description**: Users can view available spots, create new spots (if they’re owners), and update or delete their spots.
- **Routes**:
  - `GET /api/spots`: Fetch all spots.
  - `POST /api/spots`: Create a new spot.
  - `PUT /api/spots/:spotId`: Update an existing spot.
  - `DELETE /api/spots/:spotId`: Delete a spot.

## Reviews
- **Description**: Users can leave reviews on spots and view reviews left by others.
- **Routes**:
  - `POST /api/reviews/:spotId`: Add a review for a spot.
  - `DELETE /api/reviews/:reviewId`: Delete a review.

