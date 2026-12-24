# Book Library REST API (Flask or FastAPI)

## Project Description
This project develops a REST API for managing book records using Flask or FastAPI. The API supports basic Create, Read, Update and Delete (CRUD) operations, allowing users to manage library information through HTTP requests.

## Objectives
- Understand REST API fundamentals.
- Develop API endpoints for book records.
- Implement CRUD operations.
- Validate incoming requests.
- Return appropriate HTTP status codes.

## Tools and Technologies
- Python
- Flask or FastAPI
- SQLite
- Uvicorn (for FastAPI)

## Methodology
1. Define the structure of a book record.
2. Set up the selected Python web framework.
3. Create an endpoint to add book records.
4. Create endpoints to retrieve book information.
5. Implement update and delete operations.
6. Store records using SQLite or another suitable storage method.
7. Validate requests and handle errors.
8. Return suitable HTTP status codes.

## How to Run

For a Flask implementation, install:

```bash
pip install flask
```

Run:

```bash
python book_library_api.py
```

For a FastAPI implementation, install:

```bash
pip install fastapi uvicorn
```

Run:

```bash
uvicorn book_library_api:app --reload
```

## Expected Output
The API provides endpoints for creating, retrieving, updating and deleting book records. Responses contain relevant information and appropriate HTTP status codes.

## Portfolio Check
Verify that API operations return clear and appropriate status codes for successful requests, invalid inputs and missing records.

## Conclusion
This project demonstrates back-end development using Python and introduces REST API design, database operations and HTTP communication.

## Author
M. Ayshwarya
