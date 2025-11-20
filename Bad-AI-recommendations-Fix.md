sudo docker exec -it watchbuddy-db-1 psql -U watchbuddy -d watchbuddy -c "
DELETE FROM persistent_candidates 
WHERE (
    -- Before 2020 with no poster
    (year < 2020 AND (poster_path IS NULL OR poster_path = ''))
    OR
    -- Before 2020 with no release dates (neither release_date nor first_air_date)
    (year < 2020 AND 
     (release_date IS NULL OR release_date = '') AND 
     (first_air_date IS NULL OR first_air_date = ''))
    OR
    -- Any entry with no year AND no release dates (likely invalid metadata)
    ((year IS NULL OR year = 0) AND 
     (release_date IS NULL OR release_date = '') AND 
     (first_air_date IS NULL OR first_air_date = ''))
);"