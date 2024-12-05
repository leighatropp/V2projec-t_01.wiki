# Database Schema

## Users Table
- id: INTEGER (Primary Key)
- username: STRING
- email: STRING

## Spots Table
- id: INTEGER (Primary Key)
- ownerId: INTEGER (Foreign Key)
- name: STRING
- description: TEXT
