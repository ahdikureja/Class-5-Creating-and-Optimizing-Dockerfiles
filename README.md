# Class-5-Creating-and-Optimizing-Dockerfiles
# Flask + PostgreSQL with Docker Compose

This is my Class 5 project for the Plus W IT & Japanese Language course (supported by AOTS and OEC). The goal was to take a simple Flask visit-counter app, connect it to a PostgreSQL database using Docker Compose, shrink the image with a multi-stage Dockerfile, and make sure the database doesn't lose data when containers get restarted.

I built and tested this on an AWS EC2 `t3.small` Ubuntu instance.

## How It Works

Instead of running everything in a single container, Compose spins up two services that talk to each other over Docker's default network:

- **`web` (Flask):** Runs on port `5000`. Every time you hit `/`, it connects to Postgres, creates a `visits` table if one isn't there yet, inserts a row, and prints the total count.
- **`db` (PostgreSQL 16):** Stores the visit records. I added a `pg_isready` healthcheck so the Flask container waits until Postgres is actually ready before booting up.
- **`pgdata` volume:** Mounted to `/var/lib/postgresql/data` so the database lives outside the container's temporary writable layer.

For the `Dockerfile`, I used a two-stage build—installing `Flask` and `psycopg2-binary` in a full `python:3.12` builder stage and copying just the installed packages into a `python:3.12-slim` final image to keep it lightweight.

## Files

```text
flask-compose/
├── app.py             # Flask routes and Postgres connection logic
├── requirements.txt   # Python dependencies
├── Dockerfile         # Multi-stage build configuration
├── compose.yaml       # Service definitions, healthcheck, and volume setup
└── README.md
```

## Running Locally or on EC2

1. **Build the image and start both containers:**
   ```bash
   docker compose up -d --build
   ```

2. **Check that both services are up and healthy:**
   ```bash
   docker compose ps
   ```

3. **Test the app:**
   ```bash
   curl http://localhost:5000
   ```
   If you're running this on an EC2 instance, make sure inbound TCP port `5000` is open in your Security Group, then open `http://<EC2-PUBLIC-IP>:5000` in your browser (use `http://`, not `https://`). Refreshing the page increments the visit counter.

## Verifying Data Persistence

To prove the database survives container removal, tear down the stack without the `-v` flag and bring it back up:

```bash
docker compose down
docker compose up -d
```

Refreshing the page continues from the previous visit count instead of resetting to `1`. *(Note: Running `docker compose down -v` will wipe the `pgdata` volume and reset the counter.)*
