# Address Book API – FastAPI Assignment

## Overview
This project is a minimal Address Book API built using FastAPI and SQLite.
It allows users to create, update, delete, and retrieve addresses with coordinates.
Users can also retrieve addresses within a given distance from a location.

## Setup Instructions

### 1. Clone the repository
git clone <your_github_repo_link_here>
cd fastapi-address-book

### 2. Install dependencies
pip install -r requirements.txt

### 3. Run the server
uvicorn main:app --reload

### 4. Open Swagger UI
http://127.0.0.1:8000/docs

## API Endpoints
- POST /addresses → Create an address
- GET /addresses → Get all addresses
- PUT /addresses/{id} → Update an address
- DELETE /addresses/{id} → Delete an address
- GET /addresses/nearby?lat=&lon=&distance= → Get addresses within distance
