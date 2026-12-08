# Premium Hosting Bot

Telegram bot project packaged for deployment on Render using Docker.

## Included

- `main.py` — Telegram bot application
- `requirements.txt` — Python dependencies
- `Dockerfile` — Python + Node.js runtime (the bot can execute uploaded Python and JavaScript files)
- `render.yaml` — Render web service and persistent disk configuration
- `.env.example` — environment variable template

## Deploy on Render

1. Create a GitHub repository and upload all files in this folder.
2. In Render, choose **New + → Blueprint** and connect that repository.
3. Render reads `render.yaml`. Confirm the service and persistent disk plan/cost before creating it.
4. Add the required secret `BOT_TOKEN` in the Render service Environment settings. Add `OPENROUTER_API_KEY` only if AI scanning is wanted.
5. Deploy and check the service logs. The `/` health endpoint should return `bot is running....`.

`OWNER_ID` and `ADMIN_ID` are prefilled from the source file; change them in Render Environment if needed. Never commit real bot tokens or API keys to GitHub.

## Run locally

Requires Python 3.12+, Node.js, and npm.

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
cp .env.example .env       # then fill in your values
set -a && . ./.env && set +a  # macOS/Linux; set variables manually on Windows
python main.py
```

## Important security and hosting notes

**This application executes Python and JavaScript files uploaded by Telegram users as child processes.** The built-in file checks are not a secure sandbox and cannot guarantee that uploaded code is safe. A malicious upload may access the service filesystem, environment variables (including bot credentials), network, and other processes. Do not expose this as a public multi-user code-hosting service on a normal Render web service without redesigning execution around isolated, resource-limited containers/VMs and strict access controls.

The Render persistent disk is configured at `/var/data`; the app stores its SQLite database and uploaded scripts there. A paid Render plan is configured because persistent disks are not available on the free web-service tier. Confirm current Render pricing before deploying. The service uses Telegram long polling, so run only one instance/replica of this bot.

The app starts hosted child bots and scripts inside the same container. Render may restart or replace the instance; process state is not guaranteed to survive restarts. The SQLite database and uploaded files persist on the attached disk.
