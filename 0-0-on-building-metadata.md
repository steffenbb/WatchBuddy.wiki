docker compose up -d


docker logs --tail 80 watchbuddy-backend-1


powershell -NoProfile -Command "Invoke-WebRequest -UseBasicParsing -Uri 'http://localhost:5173/api/metadata/build/start' -Method POST -ContentType 'application/json' -Body '{"user_id":1,"force":false}' | Select-Object -ExpandProperty Content"

powershell -NoProfile -Command "Invoke-WebRequest -UseBasicParsing -Uri 'http://localhost:5173/api/metadata/build/status' | Select-Object -ExpandProperty Content"