# Database Schema

## Users Table
- **id**: INTEGER (Primary Key)
- **username**: STRING (Unique)
- **email**: STRING (Unique)
- **hashedPassword**: STRING
- **createdAt**: DATE
- **updatedAt**: DATE

## Spots Table
- **id**: INTEGER (Primary Key)
- **ownerId**: INTEGER (Foreign Key)
- **name**: STRING
- **description**: TEXT
- **price**: DECIMAL
- **createdAt**: DATE
- **updatedAt**: DATE

## Reviews Table
- **id**: INTEGER (Primary Key)
- **userId**: INTEGER (Foreign Key)
- **spotId**: INTEGER (Foreign Key)
- **reviewText**: TEXT
- **rating**: INTEGER
- **createdAt**: DATE
- **updatedAt**: DATE
