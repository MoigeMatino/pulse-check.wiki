# Database Schema

PulseCheck uses PostgreSQL to store user, website, notification, uptime, and SSL data. Below are the table definitions.

## User
| Field                   | Type           | Description                          |
|-------------------------|----------------|--------------------------------------|
| `id`                    | String (UUID)  | Primary key, auto-generated UUID    |
| `email`                 | String         | Unique user email                   |
| `slack_webhook`         | String (Null)  | Slack webhook URL for notifications |
| `phone_number`          | String (Null)  | Phone number for SMS notifications |

**Definition**:
```python
class User(SQLModel, table=True):
    id: str | None = Field(default_factory=lambda: str(uuid4()), primary_key=True)
    email: str = Field(..., unique=True, nullable=False)
    slack_webhook: str | None = Field(default=None)
    phone_number: str | None = Field(default=None)
    websites: List["Website"] = Relationship(back_populates="user")
    notification_preferences: List["NotificationPreference"] = Relationship(back_populates="user")
```

## Website
| Field                  | Type           | Description                          |
|------------------------|----------------|--------------------------------------|
| `id`                   | String (UUID)  | Primary key, auto-generated UUID    |
| `user_id`              | String         | Foreign key to `user.id`            |
| `url`                  | String         | Website URL                         |
| `name`                 | String         | Human-readable name                 |
| `uptime_check_interval`| Integer        | Check interval in seconds (default: 300) |
| `is_active`            | Boolean        | Enable/disable monitoring (default: true) |
| `created_at`           | DateTime (UTC) | Creation timestamp                  |
| `ssl_check_enabled`    | Boolean        | Enable/disable SSL checks (default: true) |
| `ssl_expiry_date`      | DateTime (Null)| SSL certificate expiry date         |
| `ssl_last_checked`     | DateTime (Null)| Last SSL check timestamp            |
| `warning_threshold_days`| Integer       | Days before expiry to warn (default: 30) |

**Definition**:
```python
class Website(SQLModel, table=True):
    id: str | None = Field(default_factory=lambda: str(uuid4()), primary_key=True)
    user_id: str = Field(..., foreign_key="user.id", index=True)
    url: str = Field(..., nullable=False, index=True)
    name: str = Field(..., nullable=False)
    uptime_check_interval: int = Field(default=300)
    is_active: bool = Field(default=True)
    created_at: datetime = Field(default_factory=lambda: datetime.now(timezone.utc))
    ssl_check_enabled: bool = Field(default=True)
    ssl_expiry_date: datetime | None = Field(default=None, index=True)
    ssl_last_checked: datetime | None = Field(default=None)
    warning_threshold_days: int = Field(default=30)
    user: User | None = Relationship(back_populates="websites")
```

## NotificationPreference
| Field               | Type           | Description                          |
|---------------------|----------------|--------------------------------------|
| `id`                | Integer        | Primary key, auto-incremented       |
| `user_id`           | String         | Foreign key to `user.id`            |
| `notification_type` | Enum           | `email`, `sms`, or `slack`          |
| `is_enabled`        | Boolean        | Enable/disable this type (default: true) |
| `threshold_minutes` | Integer        | Alert after X minutes downtime (default: 5) |

**Definition**:
```python
class NotificationPreference(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    user_id: str = Field(..., foreign_key="user.id")
    notification_type: NotificationType
    is_enabled: bool = Field(default=True)
    threshold_minutes: int = Field(default=5)
    user: Optional[User] = Relationship(back_populates="notification_preferences")
```

## UptimeLog
| Field            | Type           | Description                          |
|------------------|----------------|--------------------------------------|
| `id`             | Integer        | Primary key, auto-incremented       |
| `website_id`     | String         | Foreign key to `website.id`         |
| `timestamp`      | DateTime (UTC) | When the check was performed        |
| `is_up`          | Boolean        | Whether the website was up          |
| `response_time`  | Integer (Null) | Response time in milliseconds       |
| `status_code`    | Integer (Null) | HTTP status code                    |
| `error_message`  | String (Null)  | Error message if check failed       |

**Definition**:
```python
class UptimeLog(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    website_id: str = Field(..., foreign_key="website.id")
    timestamp: datetime = Field(default_factory=lambda: datetime.now(timezone.utc))
    is_up: bool
    response_time: int | None
    status_code: int | None
    error_message: str | None
```

## SSLLog
| Field         | Type           | Description                          |
|---------------|----------------|--------------------------------------|
| `id`          | Integer        | Primary key, auto-incremented       |
| `website_id`  | String         | Foreign key to `website.id`         |
| `timestamp`   | DateTime (UTC) | When the check was performed        |
| `valid_until` | DateTime       | Certificate expiration date         |
| `issuer`      | String (Null)  | Certificate issuer                  |
| `is_valid`    | Boolean        | Whether the certificate is valid    |
| `error`       | String (Null)  | Error message if check failed       |

**Definition**:
```python
class SSLLog(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    website_id: str = Field(..., foreign_key="website.id")
    timestamp: datetime = Field(default_factory=lambda: datetime.now(timezone.utc))
    valid_until: datetime
    issuer: str | None = None
    is_valid: bool
    error: str | None = None
```