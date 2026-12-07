# Deployment and operations

## Prerequisites

Docker Desktop running on Windows (WSL 2 in the intended setup), Git, and optionally Power BI Desktop. Internet access is required for initial image and dependency downloads. Use PowerShell from the repository root. The commands below assume the documented source files and patches have been consolidated in that root. A clean-clone reproduction test is still outstanding. This documentation checkpoint does not yet include the runnable source tree.

## Existing calibrated environment

```powershell
$cf = @('-f','compose.yaml','-f','compose.calibrated.yaml')
docker compose @cf up -d
docker compose @cf ps
Invoke-RestMethod http://localhost:8000/api/health
```

Expect a healthy API and PostgreSQL connection. Open http://localhost:8080. Stop without removing data:

```powershell
docker compose @cf stop
```

Never use `docker compose down -v` unless you intentionally want to destroy the persistent data. Both scenarios share the same volume.

## Fresh installation and calibration

Copy `.env.example` to `.env` only if the latter does not exist. Configure a strong local database password before the first startup. Changing the environment variable later does not automatically change the database password in an existing volume.

```powershell
if (!(Test-Path .env)) { Copy-Item .env.example .env }
# Edit .env locally before proceeding.
docker compose up -d --build
docker compose ps
```

The default scenario is the original `meridian` database. With the original API running, generate the calibrated database separately:

```powershell
Get-Content -Raw .\calibrate.py | docker compose exec -T api python - | Tee-Object -FilePath .\calibration-report.txt
```

Proceed only if the command succeeds, `CALIBRATION COMPLETE` is present and reconciliation differences are zero. The generator refuses to overwrite an existing calibrated database; a failed creation may leave an empty database. Do not delete an existing database without inspecting it and making a backup.

```powershell
Get-Content -Raw .\economic-audit.sql | docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U lab -d meridian_calibrated | Tee-Object -FilePath .\economic-audit-calibrated.txt
$cf = @('-f','compose.yaml','-f','compose.calibrated.yaml')
docker compose @cf up -d --no-deps --force-recreate --wait api
docker compose @cf restart web
Get-Content -Raw .\audit.py | docker compose @cf exec -T api python - | Tee-Object -FilePath .\audit-calibrated.txt
```

Run commands individually; stop on errors. See the [BI guide](../bi/README.md) for the analytical layer.

## Backup

```powershell
docker compose @cf exec -T db pg_dump -U lab -d meridian_calibrated -Fc -f /tmp/meridian_calibrated.dump
docker compose @cf cp db:/tmp/meridian_calibrated.dump ./meridian_calibrated.dump
docker compose @cf exec -T db pg_restore -l /tmp/meridian_calibrated.dump
```

Check each exit code. A readable dump catalogue is not a full restore test. Store the dump outside Git. Database backups do not automatically include cluster roles or BI project definitions.

## Next milestone: local AI (v3.2 candidate)

Do not include the unvalidated AI changes in the stable baseline. Apply the separately delivered Stage 07 patch on a feature branch after backing up the stable files and database. It replaces `backend/app/main.py`, `frontend/src/main.jsx`, `frontend/src/style.css`, `frontend/nginx.conf` and adds `backend/app/ai_assistant.py`, `compose.ai.yaml` and `Validate-AI.ps1`.

After copying the patch files, run the following commands individually:

```powershell
$cf = @('-f','compose.yaml','-f','compose.calibrated.yaml','-f','compose.ai.yaml')
docker compose @cf up -d ollama
docker compose @cf exec ollama ollama pull qwen2.5:3b
docker compose @cf build api web
docker compose @cf up -d --no-deps --force-recreate --wait api
docker compose @cf up -d --no-deps --force-recreate web
docker compose @cf ps
powershell -NoProfile -ExecutionPolicy Bypass -File .\Validate-AI.ps1
Get-Content -Raw .\audit.py | docker compose @cf exec -T api python - | Tee-Object -FilePath .\audit-v3.2.txt
```

Check all five evidence domains, availability of the model, LLM response mode, factual agreement with the evidence and 35 passing audit groups. Ollama is internal to the Compose network, runs on CPU by default and requires model storage. Its current floating image tag is not fully reproducible. If reverting, restore the stable source files and rebuild the API and web using the two stable Compose files; stop Ollama without deleting database volumes.
