# Architecture

PulseCheck is designed for scalability and reliability:

- **FastAPI**: Handles API requests and responses.
- **Celery**: Runs background tasks (e.g., SSL and uptime checks) with RabbitMQ as the message broker.
- **Monitoring**:
  - **SSL Checker**: Uses `socket` and `ssl` to validate certificates.
  - **Uptime Checker**: Planned HTTP-based availability checks.
- **PostgreSQL**: Stores website data and logs.
- **Notifications**: Planned integration with Twilio, Amazon SES, and Slack.

## Diagram
```mermaid
graph TD
    A[FastAPI] -->|Tasks| B[Celery]
    A -->|DB| C[PostgreSQL]
    B -->|Queue| D[RabbitMQ]
    B -->|SSL| E[Socket Checker]
    B -->|Uptime| F[HTTP Checker]
    E -->|Logs| C
    F -->|Logs| C
    A -->|Alerts| G[Twilio/SES/Slack]
```

## Flow
1. Celery schedules daily checks at midnight.
2. Tasks (SSL via `socket`, uptime via HTTP) log results to PostgreSQL.
3. API retrieves logs for users.
4. Notifications are triggered for issues (planned).