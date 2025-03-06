# Installation

## Prerequisites
- Python 3.10 or higher
- PostgreSQL
- Redis

## Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/pulse-check.git
   ```
2. Install dependencies
   ```
   pip install -r requirements.txt
   ```
3. Set up the database
   ```
   alembic upgrade head
   ```
4. Run the application:
   ```
   docker-compose up 
   ```
For detailed instructions, see the [README](https://github.com/MoigeMatino/pulse-check#readme).
