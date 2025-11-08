# WatchBuddy API & Scripts Reference

Complete reference for calling WatchBuddy APIs and running container scripts. Includes examples for both Ubuntu and PowerShell environments.

## Table of Contents
- [Quick Start](#quick-start)
- [Authentication](#authentication)
- [API Endpoints](#api-endpoints)
  - [Phase Detection](#phase-detection)
  - [SmartLists](#smartlists)
  - [AI Lists](#ai-lists)
  - [Overview](#overview)
  - [Settings](#settings)
  - [Trakt Integration](#trakt-integration)
  - [Metadata](#metadata)
  - [Ratings](#ratings)
  - [System Status](#system-status)
- [Container Scripts](#container-scripts)
- [Troubleshooting](#troubleshooting)

---

## Quick Start

### External Access (via Caddy/nginx)
If your deployment uses a reverse proxy with authentication:

**Ubuntu:**
```bash
# Add credentials to ~/.netrc
echo "machine your-domain.com login admin password yourpassword" >> ~/.netrc

# Or use basic auth inline
curl -u admin:password "http://your-domain.com/api/status/health"
```

**PowerShell:**
```powershell
# Create credential object
$user = "admin"
$pass = ConvertTo-SecureString "yourpassword" -AsPlainText -Force
$cred = New-Object System.Management.Automation.PSCredential($user, $pass)

# Make request
Invoke-RestMethod -Uri "http://your-domain.com/api/status/health" -Credential $cred
```

### Internal Access (bypassing authentication)
Run commands from inside containers to skip authentication:

**Ubuntu/PowerShell:**
```bash
# From backend container (Python urllib)
sudo docker exec -i watchbuddy-backend-1 python -c "
import urllib.request
import json

url = 'http://localhost:8000/api/status/health'
with urllib.request.urlopen(url) as response:
    print(response.read().decode('utf-8'))
"

# From frontend container (wget)
sudo docker exec -i watchbuddy-frontend-1 wget -qO- "http://backend:8000/api/status/health"
```

---

## Authentication

### Caddy Basic Auth
Most production deployments use Caddy as a reverse proxy with HTTP Basic Auth.

**Skip authentication by:**
1. Running commands inside containers (recommended for scripts)
2. Using internal Docker network hostnames (`backend:8000`, not external domain)
3. Adding credentials to requests (for external access)

**Note:** Internal container-to-container communication bypasses Caddy entirely.

---

## API Endpoints

Base URL: `http://your-domain.com/api` (external) or `http://backend:8000/api` (internal)

### Phase Detection

Viewing phases analyze your watch history to identify patterns, trends, and recommendations.

#### Get Current Phase
Retrieve your active viewing phase.

**Endpoint:** `GET /api/users/{user_id}/phases/current`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/users/1/phases/current"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/users/1/phases/current"
```

**Response:**
```json
{
  "phase": {
    "id": 42,
    "label": "Nordic Noir Marathon",
    "icon": "🔍",
    "start_at": "2025-10-15T00:00:00",
    "end_at": null,
    "item_count": 23,
    "movie_count": 8,
    "show_count": 15,
    "phase_type": "genre",
    "phase_score": 0.87,
    "explanation": "Heavy focus on Scandinavian crime dramas",
    "dominant_genres": ["thriller", "crime", "mystery"],
    "dominant_keywords": ["detective", "Nordic", "dark"],
    "representative_posters": ["https://..."],
    "franchise_name": null,
    "cohesion": 0.82,
    "watch_density": 2.3
  }
}
```

#### Get Predicted Next Phase
Predicts what you'll watch next based on recent patterns.

**Endpoint:** `GET /api/users/{user_id}/phases/predicted?lookback_days=42`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/users/1/phases/predicted?lookback_days=42"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/users/1/phases/predicted?lookback_days=42"
```

#### Get Phase History
List past viewing phases (newest first).

**Endpoint:** `GET /api/users/{user_id}/phases?limit=10`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/users/1/phases?limit=10"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/users/1/phases?limit=10"
```

#### Get Phase Timeline
Timeline view of all phases for visualization.

**Endpoint:** `GET /api/users/{user_id}/phases/timeline`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/users/1/phases/timeline"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/users/1/phases/timeline"
```

#### Refresh Phases (Recompute)
Trigger full watch history sync and phase recomputation.

**Endpoint:** `POST /api/users/{user_id}/phases/refresh`

**Ubuntu:**
```bash
curl -X POST "http://localhost:8000/api/users/1/phases/refresh" \
  -H "Content-Type: application/json" \
  -d '{"user_id": 1}'
```

**PowerShell:**
```powershell
$body = @{ user_id = 1 } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "http://localhost:8000/api/users/1/phases/refresh" `
  -ContentType "application/json" -Body $body
```

**Internal (bypassing auth):**
```bash
sudo docker exec -i watchbuddy-backend-1 python -c "
import urllib.request
import json

url = 'http://localhost:8000/api/users/1/phases/refresh'
data = json.dumps({'user_id': 1}).encode('utf-8')
headers = {'Content-Type': 'application/json'}

req = urllib.request.Request(url, data=data, headers=headers, method='POST')
with urllib.request.urlopen(req) as response:
    print(response.read().decode('utf-8'))
"
```

**Response:**
```json
{
  "status": "queued",
  "task_id": "abc-123-def",
  "sync_task_id": "xyz-789-ghi",
  "message": "Full watch history sync + phase recomputation started"
}
```

#### Get Phase Detail
Detailed info for a specific phase including member items.

**Endpoint:** `GET /api/users/{user_id}/phases/{phase_id}`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/users/1/phases/42"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/users/1/phases/42"
```

#### Convert Phase to AI List
Convert a phase into a SmartList with similar recommendations.

**Endpoint:** `POST /api/users/{user_id}/phases/{phase_id}/convert`

**Ubuntu:**
```bash
curl -X POST "http://localhost:8000/api/users/1/phases/42/convert" \
  -H "Content-Type: application/json" \
  -d '{"user_id": 1, "list_name": "More Nordic Noir"}'
```

**PowerShell:**
```powershell
$body = @{ user_id = 1; list_name = "More Nordic Noir" } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "http://localhost:8000/api/users/1/phases/42/convert" `
  -ContentType "application/json" -Body $body
```

---

### SmartLists

Dynamic recommendation lists based on filters, moods, and discovery settings.

#### Create SmartList
Create a new dynamic list.

**Endpoint:** `POST /api/smartlists`

**Ubuntu:**
```bash
curl -X POST "http://localhost:8000/api/smartlists" \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": 1,
    "name": "Chill Danish Movies",
    "media_type": "movie",
    "filters": {
      "languages": ["da"],
      "genres": ["drama", "comedy"],
      "mood_vector": {"relaxing": 0.8, "lighthearted": 0.6}
    },
    "discovery_mode": "balanced"
  }'
```

**PowerShell:**
```powershell
$body = @{
  user_id = 1
  name = "Chill Danish Movies"
  media_type = "movie"
  filters = @{
    languages = @("da")
    genres = @("drama", "comedy")
    mood_vector = @{
      relaxing = 0.8
      lighthearted = 0.6
    }
  }
  discovery_mode = "balanced"
} | ConvertTo-Json -Depth 5

Invoke-RestMethod -Method Post -Uri "http://localhost:8000/api/smartlists" `
  -ContentType "application/json" -Body $body
```

#### List All SmartLists
Get all lists for a user.

**Endpoint:** `GET /api/smartlists?user_id=1`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/smartlists?user_id=1"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/smartlists?user_id=1"
```

#### Get List Items
Retrieve items from a specific list.

**Endpoint:** `GET /api/smartlists/{list_id}/items?limit=50`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/smartlists/123/items?limit=50"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/smartlists/123/items?limit=50"
```

#### Sync List
Refresh a list with new recommendations.

**Endpoint:** `POST /api/smartlists/sync/{list_id}`

**Ubuntu:**
```bash
curl -X POST "http://localhost:8000/api/smartlists/sync/123" \
  -H "Content-Type: application/json" \
  -d '{"force_full": true}'
```

**PowerShell:**
```powershell
$body = @{ force_full = $true } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "http://localhost:8000/api/smartlists/sync/123" `
  -ContentType "application/json" -Body $body
```

#### Update List Settings
Modify list filters or discovery settings.

**Endpoint:** `PATCH /api/smartlists/{list_id}`

**Ubuntu:**
```bash
curl -X PATCH "http://localhost:8000/api/smartlists/123" \
  -H "Content-Type: application/json" \
  -d '{
    "discovery_mode": "exploratory",
    "filters": {
      "year_min": 2020,
      "obscurity_weight": 0.7
    }
  }'
```

**PowerShell:**
```powershell
$body = @{
  discovery_mode = "exploratory"
  filters = @{
    year_min = 2020
    obscurity_weight = 0.7
  }
} | ConvertTo-Json -Depth 3

Invoke-RestMethod -Method Patch -Uri "http://localhost:8000/api/smartlists/123" `
  -ContentType "application/json" -Body $body
```

#### Delete List
Remove a SmartList.

**Endpoint:** `DELETE /api/smartlists/{list_id}`

**Ubuntu:**
```bash
curl -X DELETE "http://localhost:8000/api/smartlists/123?user_id=1"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Method Delete -Uri "http://localhost:8000/api/smartlists/123?user_id=1"
```

---

### AI Lists

Natural language-based list generation using chat prompts.

#### Create AI List
Generate a list from a conversational prompt.

**Endpoint:** `POST /api/ai/create`

**Ubuntu:**
```bash
curl -X POST "http://localhost:8000/api/ai/create" \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": 1,
    "prompt": "Dark sci-fi movies like Blade Runner with strong visuals",
    "media_type": "movie",
    "target_count": 20
  }'
```

**PowerShell:**
```powershell
$body = @{
  user_id = 1
  prompt = "Dark sci-fi movies like Blade Runner with strong visuals"
  media_type = "movie"
  target_count = 20
} | ConvertTo-Json

Invoke-RestMethod -Method Post -Uri "http://localhost:8000/api/ai/create" `
  -ContentType "application/json" -Body $body
```

#### List AI Lists
Get all AI-generated lists.

**Endpoint:** `GET /api/ai/list?user_id=1`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/ai/list?user_id=1"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/ai/list?user_id=1"
```

#### Get AI List Items
Retrieve items from an AI list.

**Endpoint:** `GET /api/ai/{ai_list_id}/items`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/ai/456/items"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/ai/456/items"
```

#### Refresh AI List
Regenerate AI list with updated candidates.

**Endpoint:** `POST /api/ai/refresh/{ai_list_id}`

**Ubuntu:**
```bash
curl -X POST "http://localhost:8000/api/ai/refresh/456" \
  -H "Content-Type: application/json" \
  -d '{"user_id": 1}'
```

**PowerShell:**
```powershell
$body = @{ user_id = 1 } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "http://localhost:8000/api/ai/refresh/456" `
  -ContentType "application/json" -Body $body
```

#### Delete AI List
Remove an AI list.

**Endpoint:** `DELETE /api/ai/delete/{ai_list_id}`

**Ubuntu:**
```bash
curl -X DELETE "http://localhost:8000/api/ai/delete/456?user_id=1"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Method Delete -Uri "http://localhost:8000/api/ai/delete/456?user_id=1"
```

---

### Overview

Dashboard modules for trending, top-rated, and personalized picks.

#### Get Overview
Fetch overview modules (trending, top-rated, personalized).

**Endpoint:** `POST /api/overview`

**Ubuntu:**
```bash
curl -X POST "http://localhost:8000/api/overview" \
  -H "Content-Type: application/json" \
  -d '{"user_id": 1}'
```

**PowerShell:**
```powershell
$body = @{ user_id = 1 } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "http://localhost:8000/api/overview" `
  -ContentType "application/json" -Body $body
```

**Response:**
```json
{
  "modules": [
    {
      "id": "trending_movies",
      "title": "Trending Movies",
      "items": [...]
    },
    {
      "id": "personalized_picks",
      "title": "For You",
      "items": [...]
    }
  ]
}
```

#### Refresh Overview
Trigger overview recalculation.

**Endpoint:** `POST /api/overview/refresh`

**Ubuntu:**
```bash
curl -X POST "http://localhost:8000/api/overview/refresh" \
  -H "Content-Type: application/json" \
  -d '{"user_id": 1}'
```

**PowerShell:**
```powershell
$body = @{ user_id = 1 } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "http://localhost:8000/api/overview/refresh" `
  -ContentType "application/json" -Body $body
```

#### Get Overview Status
Check if overview is cached or needs refresh.

**Endpoint:** `GET /api/overview/status?user_id=1`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/overview/status?user_id=1"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/overview/status?user_id=1"
```

---

### Settings

System and user configuration.

#### Get All Settings
Retrieve current settings (TMDB key status, Trakt connection, fusion weights).

**Endpoint:** `GET /api/settings`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/settings"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/settings"
```

#### Set TMDB API Key
Configure TMDB API key for metadata enrichment.

**Endpoint:** `POST /api/settings/tmdb-key`

**Ubuntu:**
```bash
curl -X POST "http://localhost:8000/api/settings/tmdb-key" \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-tmdb-api-key-here"}'
```

**PowerShell:**
```powershell
$body = @{ api_key = "your-tmdb-api-key-here" } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "http://localhost:8000/api/settings/tmdb-key" `
  -ContentType "application/json" -Body $body
```

#### Get TMDB Key Status
Check if TMDB key is configured and valid.

**Endpoint:** `GET /api/settings/tmdb-key/status`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/settings/tmdb-key/status"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/settings/tmdb-key/status"
```

#### Update Fusion Settings
Adjust scoring weights (semantic, AI, popularity).

**Endpoint:** `POST /api/settings/fusion`

**Ubuntu:**
```bash
curl -X POST "http://localhost:8000/api/settings/fusion" \
  -H "Content-Type: application/json" \
  -d '{
    "semantic_weight": 0.4,
    "ai_weight": 0.3,
    "popularity_weight": 0.3
  }'
```

**PowerShell:**
```powershell
$body = @{
  semantic_weight = 0.4
  ai_weight = 0.3
  popularity_weight = 0.3
} | ConvertTo-Json

Invoke-RestMethod -Method Post -Uri "http://localhost:8000/api/settings/fusion" `
  -ContentType "application/json" -Body $body
```

#### Get Fusion Settings
Retrieve current fusion weights.

**Endpoint:** `GET /api/settings/fusion`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/settings/fusion"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/settings/fusion"
```

#### Set Timezone
Configure user timezone for watch history.

**Endpoint:** `POST /api/settings/timezone`

**Ubuntu:**
```bash
curl -X POST "http://localhost:8000/api/settings/timezone" \
  -H "Content-Type: application/json" \
  -d '{"timezone": "Europe/Copenhagen"}'
```

**PowerShell:**
```powershell
$body = @{ timezone = "Europe/Copenhagen" } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "http://localhost:8000/api/settings/timezone" `
  -ContentType "application/json" -Body $body
```

#### Get Timezone
Retrieve current timezone setting.

**Endpoint:** `GET /api/settings/timezone`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/settings/timezone"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/settings/timezone"
```

---

### Trakt Integration

OAuth and watch history synchronization.

#### Get Trakt OAuth URL
Start Trakt authorization flow.

**Endpoint:** `GET /api/trakt/oauth/url`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/trakt/oauth/url"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/trakt/oauth/url"
```

**Response:**
```json
{
  "auth_url": "https://trakt.tv/oauth/authorize?..."
}
```

#### Trakt OAuth Callback
Exchange authorization code for access tokens (usually handled by frontend).

**Endpoint:** `POST /api/trakt/oauth/callback`

**Ubuntu:**
```bash
curl -X POST "http://localhost:8000/api/trakt/oauth/callback" \
  -H "Content-Type: application/json" \
  -d '{"code": "auth-code-from-trakt", "user_id": 1}'
```

#### Get Trakt Status
Check if Trakt is connected and token validity.

**Endpoint:** `GET /api/trakt/status?user_id=1`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/trakt/status?user_id=1"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/trakt/status?user_id=1"
```

**Response:**
```json
{
  "connected": true,
  "username": "your_trakt_username",
  "last_sync": "2025-11-08T12:34:56Z"
}
```

#### Disconnect Trakt
Remove Trakt authorization.

**Endpoint:** `DELETE /api/trakt/disconnect?user_id=1`

**Ubuntu:**
```bash
curl -X DELETE "http://localhost:8000/api/trakt/disconnect?user_id=1"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Method Delete -Uri "http://localhost:8000/api/trakt/disconnect?user_id=1"
```

#### Test Trakt Connection
Verify Trakt API connectivity.

**Endpoint:** `GET /api/trakt/test?user_id=1`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/trakt/test?user_id=1"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/trakt/test?user_id=1"
```

---

### Metadata

TMDB and Trakt metadata lookups.

#### Get Metadata Status
Check metadata build progress (bootstrap system).

**Endpoint:** `GET /api/metadata/status`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/metadata/status"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/metadata/status"
```

**Response:**
```json
{
  "ready": true,
  "completed": true,
  "disabled": true,
  "message": "Metadata builder disabled (bootstrap mode)"
}
```

#### Get TMDB Metadata
Fetch TMDB metadata for a specific item.

**Endpoint:** `GET /api/metadata/tmdb/{media_type}/{tmdb_id}`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/metadata/tmdb/movie/550"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/metadata/tmdb/movie/550"
```

#### Get Trakt Metadata
Fetch Trakt metadata by Trakt ID.

**Endpoint:** `GET /api/metadata/trakt/{trakt_id}`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/metadata/trakt/12345"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/metadata/trakt/12345"
```

#### Get Metadata Options
Retrieve available genres, languages, moods, themes.

**Endpoint:** `GET /api/metadata/options/all`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/metadata/options/all"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/metadata/options/all"
```

---

### Ratings

User ratings and statistics.

#### Rate Item
Submit a rating for a movie/show.

**Endpoint:** `POST /api/ratings/rate`

**Ubuntu:**
```bash
curl -X POST "http://localhost:8000/api/ratings/rate" \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": 1,
    "trakt_id": 12345,
    "rating": 4,
    "media_type": "movie"
  }'
```

**PowerShell:**
```powershell
$body = @{
  user_id = 1
  trakt_id = 12345
  rating = 4
  media_type = "movie"
} | ConvertTo-Json

Invoke-RestMethod -Method Post -Uri "http://localhost:8000/api/ratings/rate" `
  -ContentType "application/json" -Body $body
```

#### Get Item Rating
Retrieve user rating for a specific item.

**Endpoint:** `GET /api/ratings/item/{trakt_id}?user_id=1`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/ratings/item/12345?user_id=1"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/ratings/item/12345?user_id=1"
```

#### Get Rating Stats
Get overall rating statistics for user.

**Endpoint:** `GET /api/ratings/stats?user_id=1`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/ratings/stats?user_id=1"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/ratings/stats?user_id=1"
```

#### Get User Ratings
List all ratings by user.

**Endpoint:** `GET /api/ratings/user/{user_id}?limit=50`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/ratings/user/1?limit=50"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/ratings/user/1?limit=50"
```

---

### System Status

Health checks, metrics, and worker status.

#### Health Check
Quick service health verification.

**Endpoint:** `GET /api/status/health`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/status/health"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/status/health"
```

**Response:**
```json
{
  "status": "healthy",
  "database": "ok",
  "redis": "ok",
  "elasticsearch": "ok",
  "faiss": "ok"
}
```

#### Get System Metrics
Detailed system statistics.

**Endpoint:** `GET /api/status/metrics`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/status/metrics"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/status/metrics"
```

**Response:**
```json
{
  "persistent_candidates": 1466937,
  "user_lists": 12,
  "list_items": 456,
  "faiss_vectors": 1466937,
  "elasticsearch_docs": 1466937,
  "celery_queue_length": 3
}
```

#### Get Worker Status
Check Celery worker health and active tasks.

**Endpoint:** `GET /api/status/workers`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/status/workers"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/status/workers"
```

**Response:**
```json
{
  "workers": {
    "creation": {
      "status": "active",
      "active_tasks": 1
    },
    "sync": {
      "status": "active",
      "active_tasks": 0
    },
    "maintenance": {
      "status": "active",
      "active_tasks": 0
    }
  }
}
```

#### Get Sync Status
Check list sync progress.

**Endpoint:** `GET /api/status/sync?user_id=1`

**Ubuntu:**
```bash
curl "http://localhost:8000/api/status/sync?user_id=1"
```

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/api/status/sync?user_id=1"
```

---

## Container Scripts

Execute Python scripts directly inside backend container for administrative tasks.

### General Script Execution Pattern

**Template:**
```bash
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python app/scripts/SCRIPT_NAME.py"
```

**Important:** Always set `PYTHONPATH=/app` to ensure proper imports.

---

### Phase & Watch History Scripts

#### Compute Phases Now
Force immediate watch history sync and phase detection.

**Script:** `app/scripts/compute_phases_now.py`

**Usage:**
```bash
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python app/scripts/compute_phases_now.py"
```

**What it does:**
- Performs full Trakt watch history sync
- Runs phase detection algorithm
- Prints detected phases with labels and time ranges

**When to use:** After connecting Trakt or when phases seem stale.

---

### Database Inspection Scripts

#### Check Database Stats
View database statistics including table sizes and column coverage.

**Script:** `app/scripts/check_db_stats.py`

**Usage:**
```bash
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python app/scripts/check_db_stats.py"
```

**Output:** Row counts, column coverage percentages, null/empty analysis.

#### Check Candidate Stats
Inspect persistent candidate pool quality.

**Script:** `app/scripts/check_candidate.py`

**Usage:**
```bash
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python app/scripts/check_candidate.py"
```

#### Check ID Overlap
Analyze TMDB ↔ Trakt ID mapping coverage.

**Script:** `app/scripts/check_id_overlap.py`

**Usage:**
```bash
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python app/scripts/check_id_overlap.py"
```

**What it shows:** How many candidates have Trakt IDs, TMDB IDs, both, or neither.

---

### FAISS & Elasticsearch Scripts

#### Check FAISS Index
Verify FAISS vector index health.

**Script:** `app/scripts/check_faiss_index.py`

**Usage:**
```bash
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python app/scripts/check_faiss_index.py"
```

**Output:** Vector count, index dimensions, search latency test.

#### Build FAISS from Existing Data
Rebuild FAISS index from database embeddings.

**Script:** `app/scripts/build_faiss_from_existing.py`

**Usage:**
```bash
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python app/scripts/build_faiss_from_existing.py"
```

**When to use:** After database restore or if FAISS index is corrupted.

---

### List & Sync Analysis

#### Analyze Sync Performance
Measure list sync performance and identify bottlenecks.

**Script:** `app/scripts/analyze_sync_simple.py`

**Usage:**
```bash
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python app/scripts/analyze_sync_simple.py"
```

**Output:** Sync times, candidate sourcing breakdown, cache hit rates.

#### Analyze AI List Quality
Evaluate AI-generated list coherence and diversity.

**Script:** `app/scripts/analyze_ai_lists_quality.py`

**Usage:**
```bash
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python app/scripts/analyze_ai_lists_quality.py"
```

---

### Manual Sync Scripts

#### Trigger List Sync
Manually sync a specific SmartList (uses HTTP API internally).

**Script:** `tests/manual/trigger_sync.py`

**Usage:**
```bash
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python tests/manual/trigger_sync.py LIST_ID"

# View items instead of syncing
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python tests/manual/trigger_sync.py LIST_ID items"
```

**Example:**
```bash
# Sync list 42
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python tests/manual/trigger_sync.py 42"
```

#### Sync All Lists
Trigger sync for all user lists sequentially.

**Script:** `tests/manual/trigger_sync_all.py`

**Usage:**
```bash
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python tests/manual/trigger_sync_all.py"
```

---

### Debug Scripts

#### Check Lists
Inspect all SmartLists and their item counts.

**Script:** `tests/debug/check_lists.py`

**Usage:**
```bash
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python tests/debug/check_lists.py"
```

**Output:** List ID, name, item count, last sync time, status.

#### Check List Items (Detailed)
View sample items from a specific list with metadata.

**Script:** `tests/debug/check_list_items.py`

**Usage:**
```bash
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python tests/debug/check_list_items.py LIST_ID"
```

#### Analyze Enrichment
Check TMDB metadata enrichment coverage.

**Script:** `tests/debug/analyze_enrichment.py`

**Usage:**
```bash
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python tests/debug/analyze_enrichment.py"
```

**Output:** Percentage of candidates with posters, overviews, genres, keywords.

---

### Import & Export Scripts

#### AI List Export/Import
Backup or restore AI lists as JSON.

**Script:** `app/scripts/ai_export_import.py`

**Export:**
```bash
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python app/scripts/ai_export_import.py export /tmp/ai_lists_backup.json"
sudo docker cp watchbuddy-backend-1:/tmp/ai_lists_backup.json ./ai_lists_backup.json
```

**Import:**
```bash
sudo docker cp ./ai_lists_backup.json watchbuddy-backend-1:/tmp/ai_lists_backup.json
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python app/scripts/ai_export_import.py import /tmp/ai_lists_backup.json"
```

---

### Backfill Scripts

#### Backfill Trakt Lists
Fetch and import public Trakt lists.

**Script:** `app/scripts/backfill_trakt_lists.py`

**Usage:**
```bash
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python app/scripts/backfill_trakt_lists.py"
```

#### Backfill Cast & Keywords
Enrich existing candidates with cast and keyword metadata.

**Script:** `app/scripts/backfill_cast_keywords.py`

**Usage:**
```bash
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python app/scripts/backfill_cast_keywords.py"
```

**Note:** This runs a batch TMDB enrichment job—can take hours for large databases.

---

## Troubleshooting

### Common Issues

#### 401 Unauthorized
**Problem:** Caddy reverse proxy requires authentication.

**Solutions:**
1. Add credentials to request (see [Authentication](#authentication))
2. Run commands from inside containers to bypass auth
3. Temporarily disable auth in Caddyfile for testing

#### Connection Refused (Errno 111)
**Problem:** Service not reachable or container not running.

**Check container status:**
```bash
sudo docker ps
```

**Check logs:**
```bash
sudo docker logs --tail 50 watchbuddy-backend-1
```

**Restart service:**
```bash
sudo docker compose restart backend
```

#### PYTHONPATH Errors
**Problem:** `ModuleNotFoundError: No module named 'app'`

**Solution:** Always include `PYTHONPATH=/app` in docker exec commands:
```bash
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python app/scripts/script.py"
```

#### Task Not Running
**Problem:** Celery task queued but never executes.

**Check worker logs:**
```bash
sudo docker logs -f watchbuddy-celery-creation-1
sudo docker logs -f watchbuddy-celery-sync-1
```

**Check queue length:**
```bash
sudo docker exec -i watchbuddy-redis-1 redis-cli LLEN creation
sudo docker exec -i watchbuddy-redis-1 redis-cli LLEN sync
```

**Restart workers:**
```bash
sudo docker compose restart celery celery-beat
```

#### Empty Response or 404
**Problem:** API endpoint not found or no data.

**Check API registration:**
```bash
curl "http://localhost:8000/docs"
```
(FastAPI auto-generates documentation at /docs)

**Check database:**
```bash
sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python app/scripts/check_db_stats.py"
```

---

### Debugging Workflow

1. **Check service health:**
   ```bash
   curl "http://localhost:8000/api/status/health"
   ```

2. **View backend logs:**
   ```bash
   sudo docker logs --tail 100 watchbuddy-backend-1
   ```

3. **Check database connection:**
   ```bash
   sudo docker exec -it watchbuddy-db-1 psql -U watchbuddy -d watchbuddy -c "SELECT COUNT(*) FROM persistent_candidates;"
   ```

4. **Verify Redis connectivity:**
   ```bash
   sudo docker exec -i watchbuddy-redis-1 redis-cli PING
   ```

5. **Test FAISS index:**
   ```bash
   sudo docker exec -i watchbuddy-backend-1 sh -c "cd /app && PYTHONPATH=/app python app/scripts/check_faiss_index.py"
   ```

6. **Check Celery workers:**
   ```bash
   curl "http://localhost:8000/api/status/workers"
   ```

---

### Getting Help

**Log collection command:**
```bash
# Save all logs for issue reporting
sudo docker compose logs --tail 200 > watchbuddy_logs.txt
```

**System info:**
```bash
# Container status
sudo docker ps

# Resource usage
sudo docker stats --no-stream

# Network connectivity
sudo docker exec -i watchbuddy-backend-1 ping -c 3 redis
sudo docker exec -i watchbuddy-backend-1 ping -c 3 db
```

---

## Quick Reference Card

### Most Common Operations

| Task | Command |
|------|---------|
| Check system health | `curl http://localhost:8000/api/status/health` |
| Refresh phases | Internal POST to `/api/users/1/phases/refresh` |
| Sync SmartList | `python tests/manual/trigger_sync.py LIST_ID` |
| View database stats | `python app/scripts/check_db_stats.py` |
| Check workers | `curl http://localhost:8000/api/status/workers` |
| View container logs | `sudo docker logs -f watchbuddy-backend-1` |
| Restart backend | `sudo docker compose restart backend` |
| Access database | `sudo docker exec -it watchbuddy-db-1 psql -U watchbuddy` |

### Container Names
- `watchbuddy-backend-1` - FastAPI backend
- `watchbuddy-frontend-1` - React frontend (nginx/Vite)
- `watchbuddy-db-1` - PostgreSQL database
- `watchbuddy-redis-1` - Redis cache & broker
- `watchbuddy-elasticsearch-1` - Elasticsearch search engine
- `watchbuddy-celery-creation-1` - Worker for list generation & phases
- `watchbuddy-celery-sync-1` - Worker for watch history & list syncs
- `watchbuddy-celery-maintenance-1` - Worker for cleanup & nightly tasks
- `watchbuddy-celery-beat-1` - Periodic task scheduler

---

**Last Updated:** November 8, 2025  
**Version:** 1.0.0
