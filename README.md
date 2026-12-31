# RoomBook
API de consultation des salles avec Flask, PostgreSQL, Redis et Nginx.

## Demarrage (PowerShell)
1. Copier la configuration : `Copy-Item .env.example .env`
2. Demarrer : `docker compose up -d`
3. Tester : `curl.exe http://localhost:8000/salles`

Adminer : `docker compose --profile outils up -d`
