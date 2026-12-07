# GitHub publication checklist

Repository: [meridian-enterprise-lab](https://github.com/wagner-stoffel/meridian-enterprise-lab).

Visibility: public. Status: work in progress.

Description: Integrated enterprise management laboratory featuring ERP, business intelligence, operational analytics and local artificial intelligence.

Suggested topics: `erp`, `fastapi`, `react`, `postgresql`, `docker-compose`, `power-bi`, `business-intelligence`, `data-engineering`, `ollama`, `enterprise-software`.

## Before committing source

- Preserve the stable v3.1 source and original operational databases. Do not apply the AI candidate to the stable branch prematurely.
- Consolidate the actual installed source tree, calibration scripts, audit scripts, SQL views, DAX/TMDL files and corrected PBIP definitions. Include only intended project files.
- Replace or translate old Markdown files in patch folders before committing them. Keep public documentation, issue titles and commit messages in English. Operational identifiers and existing model bindings remain unchanged.
- Review every staged file, including `.env.example`, Compose configuration, Power Query definitions and screenshots. Examples must contain placeholders only; no actual credentials, access tokens, local user paths or database dumps. The project uses lab-only configuration defaults; they are not safe for production.
- Exclude caches, logs, local settings and backups. Do not ignore all SQL files: SQL installation scripts are part of the source.
- Select a licence explicitly before calling the project open source.

## Source publication

The public repository already contains the documentation checkpoint. Clone it into a separate working directory, copy only reviewed stable source files into the clone, and retain the published documentation. Do not overwrite the existing local deployment.

```powershell
git clone https://github.com/wagner-stoffel/meridian-enterprise-lab.git
cd meridian-enterprise-lab
# Copy reviewed source files here before staging.
git status --short
git add -n .
# Review the dry-run list and source contents before staging.
git add .
git diff --cached --stat
git diff --cached
git commit -m "Consolidate validated Meridian v3.1 source baseline"
git push
```

Authenticate through Git's normal credential flow; never paste a token into a command or documentation. After verifying the published stable baseline, optionally tag it `v3.1.0` and push that tag. Start AI work on a separate feature branch.

The initial publication is documentation only, not a verified complete source distribution.
