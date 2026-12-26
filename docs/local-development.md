# Local development

How to run Giliran's dependencies on your machine.

## Prerequisites

- .NET 10 SDK
- Docker Desktop (on Windows it runs on WSL2)
- `dotnet-ef` pinned to 10.x: `dotnet tool install --global dotnet-ef --version "10.*"`

## First-time setup

1. Create your local `.env` from the example (it is git-ignored, so it never reaches GitHub):

   ```powershell
   Copy-Item .env.example .env
   ```

2. Open `.env` and set `MSSQL_SA_PASSWORD`. SQL Server rejects weak passwords and the container
   stops on its own. Use 12+ characters with at least 3 of: uppercase, lowercase, digits, symbols.
   Avoid `$`, `#`, quotes and spaces.

3. Start SQL Server and wait until the status shows `(healthy)`:

   ```powershell
   docker compose up -d
   docker compose ps
   ```

## Everyday Docker Compose commands

| Command | What it does | Database data |
|---|---|---|
| `docker compose up -d` | Start the containers in the background | — |
| `docker compose ps` | Show status and health | — |
| `docker compose logs sqlserver` | Show SQL Server logs | — |
| `docker compose stop` | Stop the containers | Kept |
| `docker compose down` | Stop and remove the containers | Kept (named volume) |
| `docker compose down -v` | Remove the containers **and the volume** | **Deleted** |

SQL Server uses about 2 GB of RAM. Run `docker compose stop` when you're not working on Giliran.

## Connect with sqlcmd

`sqlcmd` ships inside the SQL Server image, so nothing extra needs installing:

```powershell
docker compose exec sqlserver bash
```

Then, inside the container (the password comes from the container's environment, so you don't type it):

```bash
/opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P "$MSSQL_SA_PASSWORD" -C
```

At the `1>` prompt, run a query and end it with `GO`:

```sql
SELECT name FROM sys.databases;
GO
```

Type `exit` to leave `sqlcmd`, and `exit` again to leave the container.

## Troubleshooting

- **The container stops right after starting:** usually a weak password. Check `docker compose logs sqlserver`.
- **`required variable MSSQL_SA_PASSWORD is missing a value`:** `.env` is missing or the value is empty.
  Repeat the first-time setup.
- **Port 1433 is already in use:** another SQL Server is running on this machine. Stop it, or change the
  left side of the port mapping in `docker-compose.yml` (for example `"127.0.0.1:14330:1433"`).
