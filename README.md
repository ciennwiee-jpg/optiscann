# OptiScan

## Local PostgreSQL setup

To run the app against a local PostgreSQL database:

1. Install Docker Desktop if needed.
2. Start PostgreSQL:
   ```bash
   docker compose up -d
   ```
3. Set the environment variable before launching the app:
   ```bash
   set OPTISCAN_DB_DSN=postgresql://optiscan:optiscan@localhost:5432/optiscan
   ```
4. Run the migration helper:
   ```bash
   g:/Website/.venv/Scripts/python.exe scripts/migrate_to_postgres.py
   ```

The app will create the required tables automatically if they do not exist.
