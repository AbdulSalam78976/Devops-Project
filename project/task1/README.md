# Task 1 – Dockerize the Complaint Management System

## Architecture
```
Browser ──► frontend (nginx :80, Flutter web) ──/api──► backend (Node :4000) ──► mongo (:27017)
```

| Component | Folder | Dockerfile | Base image |
|---|---|---|---|
| Frontend | `frontend/` | `frontend/Dockerfile` | multi-stage: `ghcr.io/cirruslabs/flutter:stable` builds, `nginx:alpine` serves |
| Backend | `backend/` | `backend/Dockerfile` | `node:20-alpine` |
| Database | — | official image | `mongo:7` |

### Key files
- **backend/Dockerfile**: installs production dependencies only (`npm ci --omit=dev`), runs as the non-root `node` user, and exposes port 4000.
- **frontend/Dockerfile**: stage 1 runs `flutter build web --dart-define=API_URL=/api`, so the app calls the API on the same host. Stage 2 copies `build/web` into nginx. The final image contains no Flutter SDK.
- **frontend/nginx.conf**: serves the SPA, falls back to `index.html`, and proxies `/api/` to the `backend` service.
- **docker-compose.yml**: runs all three containers together, with named volumes for the Mongo data and the uploaded files.
- **.env.example**: the backend secrets template. Copy it to `.env`. The real `.env` is never committed.

### Code change made for Docker
`frontend/lib/data/api_service.dart` had `http://localhost:4000/api` hardcoded. It now reads the URL at build time:
```dart
final String baseUrl = const String.fromEnvironment("API_URL", defaultValue: "http://localhost:4000/api");
```
The default is unchanged, so local development still works as before.

## Run on Fedora VM

### 1. Install Docker
```bash
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager addrepo --from-repofile=https://download.docker.com/linux/fedora/docker-ce.repo
sudo dnf -y install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker $USER && newgrp docker
docker --version
```
> On older Fedora (dnf4), use `sudo dnf config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo` instead.

### 2. Build and run
```bash
cd devops/project/task1
cp .env.example .env        # then fill in real values
docker compose up -d --build
docker compose ps
```
Open **http://localhost:8080**. Check the API with `curl http://localhost:8080/api/auth/login -X POST`.

### 3. Useful commands
```bash
docker compose logs -f backend
docker images | grep cms
docker compose down          # add -v to also delete the data volumes
```
