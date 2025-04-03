# SSL Status Checking

PulseCheck’s SSL monitoring tracks certificate health, logging results and notifying users of issues.

## Overview
- **Purpose**: Ensure SSL certificates are valid and not expiring soon.
- **Frequency**: Daily at midnight via Celery.
- **Method**: Python `socket` and `ssl` libraries.

## Architecture
- **Checker**: Background task fetches certificates via `socket`.
- **Task Queue**: Celery with RabbitMQ.
- **Database**: Logs in `SSLLog` table.
- **API**: FastAPI endpoints for logs.

### Flow
1. Celery triggers SSL checks at midnight.
2. Task connects via `socket`, validates certificate, and logs to `SSLLog`.
3. Notifications queued for issues (planned).

## API Endpoints
- **POST /websites/{website_id}/ssl-checks**: Check SSL status for a specific website stored in the database.
- **GET /ssl-checks**: Ad hoc SSL status check for an arbitrary URL.
- **GET /websites/{website_id}/ssl-logs**: Retrieve logs.

## Troubleshooting
- **No Logs**:
  - Check RabbitMQ: `docker logs rabbitmq`.
  - Restart: `docker-compose restart rabbitmq celery`.