ubuntu@watchbuddy:~/watchbuddy$ sudo docker exec -i watchbuddy-db-1 psql -U watchbuddy -d watchbuddy -c "DELETE FROM persistent_candidates WHERE is_adult = true;"
