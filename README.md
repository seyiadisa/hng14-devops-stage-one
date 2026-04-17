# Stage 1 API - Bun + Nginx Deployment

## Overview

This project is a simple API built using **Bun**. It exposes three endpoints and is deployed on an AWS EC2 server behind an Nginx reverse proxy.

---

## Live URL

http://hng14-devops-seyi.duckdns.org/

---

## Run Locally

### 1. Install Bun

```bash
curl -fsSL https://bun.sh/install | bash
source ~/.bashrc
```

### 2. Clone the repository

```bash
git clone https://github.com/seyiadisa/hng14-devops-stage-two stage-one
cd stage-one
```

### 3. Start the server

```bash
bun run index.ts
```

The server runs on:

http://127.0.0.1:3000

## API Endpoints

### GET /

Response:

```json
{
  "message": "API is running"
}
```

### GET /health

Response:

```json
{
  "message": "healthy"
}
```

### GET /me

Response:

```json
{
  "name": "Oluwaseyi Adisa",
  "email": "oluwaseyiadisaa@gmail.com",
  "github": "https://github.com/seyiadisa"
}
```

## Notes

- All endpoints return HTTP status `200`.
- Content-Type is `application/json`.
- The application runs on a private port and is served publicly via Nginx.
