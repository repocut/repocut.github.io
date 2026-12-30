# 2027 RepoCut Self-Hosted Starter Kit + Docker Cheat Sheet

> Built by **RepoCut** (`https://repocut.github.io`) — every free repo, AI stack, and Windows power tool cut to the signal.

---

## 1. One-Command Installs (Copy & Paste)

| Tool | Replaces | Install / Run Command |
| :--- | :--- | :--- |
| **Ollama** | Paid AI chat subscriptions | `ollama run deepseek-r1` |
| **n8n** | Zapier / Make per-task fees | `docker run -p 5678:5678 n8nio/n8n` |
| **Firecrawl** | Expensive web scrapers | `git clone https://github.com/firecrawl/firecrawl` |
| **Stirling-PDF** | Adobe Acrobat Pro ($20/mo) | `docker run -p 8080:8080 docker.stirlingpdf.com/stirlingtools/stirling-pdf` |
| **Immich** | Google Photos / iCloud+ | `docker compose up -d` |
| **RustDesk** | TeamViewer | `winget install RustDesk.RustDesk` |
| **Upscayl** | Cloud AI photo upscalers | `winget install Upscayl.Upscayl` |
| **LocalSend** | AirDrop (Cross-OS) | `winget install -e --id LocalSend.LocalSend` |
| **UniGetUI** | Manual app updaters | `winget install Devolutions.UniGetUI` |

---

## 2. Docker Compose Cheat Sheet

```bash
# Start full stack in the background
docker compose up -d

# Follow live logs (Ctrl+C exits log view, keeps containers running)
docker compose logs -f

# Update all images safely and recreate only changed containers
docker compose pull && docker compose up -d

# Stop containers cleanly (preserves named volumes)
docker compose down

# Check container health & ports
docker compose ps

# Inspect disk usage & remove unused old images
docker system df
docker image prune -f
```

---

## 3. Local AI Research Agent — 6-Repo Port Map

Download compose file:
```bash
curl -LO https://repocut.github.io/stacks/local-ai-research-agent/docker-compose.yml
docker compose up -d
```

| Service | Local Port | Purpose |
| :--- | :--- | :--- |
| **Ollama** | `http://localhost:11434` | Local LLM inference (`deepseek-r1`, `qwen`, `gemma`) |
| **Open WebUI** | `http://localhost:3000` | Private ChatGPT-style interface |
| **SearXNG** | `http://localhost:8080` | Privacy metasearch + JSON API for agents |
| **Firecrawl** | `http://localhost:3002` | Clean Markdown scraper for RAG & LLMs |
| **n8n** | `http://localhost:5678` | Visual workflow & agent orchestration |

---

## 4. Security & Self-Hosting Quick Checklist

- [ ] **Never expose raw database/admin ports publicly** — bind internal services to `127.0.0.1` or put them behind Caddy / Nginx Proxy Manager / Cloudflare Tunnel.
- [ ] **Keep secrets in `.env`** (add `.env` to `.gitignore` — never commit API keys or passwords).
- [ ] **Enable firewall (`ufw`)** on any VPS: allow only SSH (`22` or custom port), `80`, and `443`.
- [ ] **Use strong SSH keys** and disable password login on production VPS instances.
- [ ] **Schedule automatic backups** for persistent Docker volumes (`Immich` photos, `n8n` workflows, `Memos` notes) using `restic` or automated snapshots.
- [ ] **Pin versions or review changelogs** before running `docker compose pull` on critical stacks.
