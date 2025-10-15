docker compose up -d
Auto approved by rule docker compose


docker logs --tail 80 watchbuddy-backend-1
Auto approved by rule docker logs


powershell -NoProfile -Command "Invoke-WebRequest -UseBasicParsing -Uri 'http://localhost:5173/api/metadata/build/start' -Method POST -ContentType 'application/json' -Body '{"user_id":1,"force":false}' | Select-Object -ExpandProperty Content"

powershell -NoProfile -Command "Invoke-WebRequest -UseBasicParsing -Uri 'http://localhost:5173/api/metadata/build/status' | Select-Object -ExpandProperty Content"