# Dummy Error App

This Flask application is designed for demonstration purposes, containing intentional bugs to test error handling and SRE observability tools.

## Endpoints

- `GET /health`: Returns a healthy status.
- `POST /auth/login`: Triggers a `TypeError` if the Authorization header is missing.
- `GET /api/data`: Triggers a database connection leak, eventually leading to pool exhaustion.

## Requirements
- Python 3.x
- Flask
