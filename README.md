# n8n + ngrok + WAHA Docker Compose

Workflow automation stack dengan n8n, ngrok tunnel, dan WhatsApp API (WAHA).

## Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   ngrok     │────▶│     n8n     │◀────│  PostgreSQL │
│  (tunnel)   │     │  (webhook)  │     │  (database) │
└─────────────┘     └──────┬──────┘     └─────────────┘
                           │
                           ▼
                    ┌─────────────┐
                    │    waha     │
                    │ (WhatsApp)  │
                    └─────────────┘
```

## Services

| Service | Description | Port | Image |
|---------|-------------|------|-------|
| **n8n** | Workflow automation platform | 5678 | `n8nio/n8n:latest` |
| **PostgreSQL** | Database for n8n | 5432 (internal) | `postgres:15-alpine` |
| **ngrok** | Public tunnel for webhooks | 4040 | `ngrok/ngrok:latest` |
| **waha** | WhatsApp HTTP API | 3000 | `devlikeapro/waha:latest` |

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)
- [ngrok account](https://ngrok.com/signup) (free tier works)

## Quick Start

### 1. Clone atau download repository ini

```bash
cd n8n-docker-compose
```

### 2. Konfigurasi Environment

Copy file `.env.example` ke `.env`:

```bash
cp .env.example .env
```

Edit file `.env` dan set minimal:

```env
# REQUIRED: Get from https://dashboard.ngrok.com/get-started/your-authtoken
NGROK_AUTHTOKEN=your-ngrok-authtoken-here

# Recommended: Change default passwords
N8N_BASIC_AUTH_PASSWORD=your-secure-password
N8N_ENCRYPTION_KEY=your-random-secret-key-min-16-chars
POSTGRES_PASSWORD=your-postgres-password
```

### 3. Start Services

```bash
docker-compose up -d
```

Tunggu sekitar 30-60 detik untuk semua service start.

## Access Points

| Service | URL | Description |
|---------|-----|-------------|
| n8n | http://localhost:5678 | Workflow editor (login dengan basic auth) |
| ngrok Dashboard | http://localhost:4040 | Lihat public URL dan traffic |
| WAHA API | http://localhost:3000 | WhatsApp API endpoints |
| WAHA Swagger | http://localhost:3000/api | API documentation |

## ngrok Webhook URL

Setelah services running, dapatkan public URL dari ngrok dashboard:

1. Buka http://localhost:4040
2. Copy URL yang terlihat (contoh: `https://abc123.ngrok-free.app`)
3. (Opsional) Set ke `WEBHOOK_URL` di `.env` dan restart n8n

## WhatsApp Integration

### 1. Start WhatsApp Session

```bash
curl -X POST http://localhost:3000/api/sessions/default/start
```

### 2. Scan QR Code

```bash
curl http://localhost:3000/api/sessions/default/auth/qr
```

Atau buka Swagger UI: http://localhost:3000/api

### 3. Send Message

```bash
curl -X POST http://localhost:3000/api/sendText \
  -H "Content-Type: application/json" \
  -d '{
    "chatId": "628123456789@s.whatsapp.net",
    "text": "Hello from WAHA!",
    "session": "default"
  }'
```

### Format Chat ID

| Type | Format | Example |
|------|--------|---------|
| Personal | `{number}@s.whatsapp.net` | `628123456789@s.whatsapp.net` |
| Group | `{groupid}@g.us` | `123456789@g.us` |

## n8n WhatsApp Workflow

1. Buka n8n di http://localhost:5678
2. Login dengan credentials dari `.env`
3. Buat workflow baru
4. Gunakan **HTTP Request** node untuk call WAHA API
5. Contoh webhook trigger:
   - **Webhook** node → URL otomatis dari ngrok
   - **HTTP Request** node → Send message via WAHA

## Useful Commands

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# View specific service logs
docker-compose logs -f n8n
docker-compose logs -f waha

# Stop all services
docker-compose down

# Stop and remove volumes (WARNING: deletes all data!)
docker-compose down -v

# Restart specific service
docker-compose restart n8n

# Update images
docker-compose pull
docker-compose up -d

# Check service status
docker-compose ps
```

## Environment Variables

### n8n

| Variable | Default | Description |
|----------|---------|-------------|
| `N8N_BASIC_AUTH_USER` | `admin` | Username login |
| `N8N_BASIC_AUTH_PASSWORD` | `password` | Password login |
| `N8N_ENCRYPTION_KEY` | - | Key untuk encrypt credentials (min 16 chars) |
| `WEBHOOK_URL` | - | Public URL untuk webhooks |

### Database

| Variable | Default | Description |
|----------|---------|-------------|
| `POSTGRES_USER` | `n8n` | Database user |
| `POSTGRES_PASSWORD` | `n8npassword` | Database password |
| `POSTGRES_DB` | `n8n` | Database name |

### ngrok

| Variable | Required | Description |
|----------|----------|-------------|
| `NGROK_AUTHTOKEN` | Yes | Authtoken dari ngrok dashboard |
| `NGROK_DOMAIN` | No | Custom static domain (paid plan) |

### WAHA

| Variable | Default | Description |
|----------|---------|-------------|
| `WHATSAPP_DEFAULT_ENGINE` | `NOWEB` | Engine: NOWEB atau WEBJS |
| `WHATSAPP_API_KEY` | - | API key untuk authentication |
| `WHATSAPP_HOOK_URL` | - | Default webhook URL |
| `WAHA_IMAGE` | `devlikeapro/waha:latest` | Image: latest atau plus |

## Troubleshooting

### n8n tidak bisa start

```bash
# Check logs
docker-compose logs n8n

# Restart n8n
docker-compose restart n8n
```

### ngrok tidak connect

Pastikan `NGROK_AUTHTOKEN` sudah di-set di `.env`:

```bash
# Verify
docker-compose logs ngrok
```

### WAHA session expired

```bash
# Restart waha service
docker-compose restart waha

# Atau hapus session dan restart
docker-compose down
# Hapus volume waha (WARNING: data WhatsApp terhapus!)
docker volume rm n8n-docker-compose_waha_data
docker-compose up -d
```

### Reset semua data

```bash
# WARNING: This will delete all workflows, credentials, and data!
docker-compose down -v
```

## WAHA Documentation

- [GitHub](https://github.com/devlikeapro/waha)
- [Documentation](https://waha.devlike.pro/)
- [Swagger API](http://localhost:3000/api)

## Security Notes

- **Jangan commit file `.env`** - sudah di-ignore di `.gitignore`
- Ganti default passwords sebelum deploy ke production
- Gunakan `N8N_ENCRYPTION_KEY` yang strong (min 16 karakter)
- Untuk production, pertimbangkan:
  - HTTPS dengan reverse proxy (nginx/traefik)
  - Stronger authentication
  - Network isolation
  - Regular backups

## License

MIT License - Feel free to use and modify!
