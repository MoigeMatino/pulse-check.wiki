# Installation

## Prerequisites

*   **Docker & Docker Compose**: For running the app and tests.
*   **Python 3.12+**: For local development outside Docker.
*   **RabbitMQ**: Message broker for Celery tasks.
*   **PostgreSQL**: Production database (SQLite for testing).

## Steps

1.  **Clone the Repository**:    
    ```
    curl http://localhost:8000/docs
    ```
    
2. Set Up Environment: Create a .env file:
   ```
    DATABASE_URL=postgresql://user:password@localhost:5432/pulsecheck
    RABBITMQ_URL=amqp://guest:guest@localhost:5672//
   ```
3. **Run with Docker Compose**:
   ```
   docker-compose up --build
   ```    
- This starts FastAPI, Celery, RabbitMQ, and PostgreSQL (if configured).

4. **Verify**: Check the API:
    ```
    curl http://localhost:8000/docs
    ```
## Local Development (Optional)

1.  Install dependencies:
    
    ```
    uvicorn app.main:app --reload
    ```

2.  Run RabbitMQ separately (e.g., via Docker):
    
    ```
    docker run -d -p 5672:5672 rabbitmq:3
    ```
    
3.  Start the app:
    ```
    uvicorn app.main:app --reload
    ```