# Spotify API to MySQL Data Pipeline (Python and SQL)

Automating the collection of Spotify track data through the Spotify Web API, storing it in a MySQL database, and analysing it with SQL.

**Tools:** Python (spotipy, mysql-connector), MySQL, Spotify Web API &nbsp;|&nbsp; **Techniques:** API authentication, ETL, regex, parameterised SQL inserts, CASE segmentation

## Business question

Instead of copying track details by hand, can I build a repeatable pipeline that pulls track data from Spotify into a database, ready for analysis? Once the data is stored, the SQL answers four questions:

1. Which track is the most popular?
2. What is the average popularity?
3. Which tracks are longer than 4 minutes?
4. How do tracks split across popularity bands?

## How the pipeline works

```mermaid
flowchart LR
    A[Track URLs<br/>.txt file] --> B[Python<br/>extract track ID with regex]
    B --> C[Spotify Web API<br/>fetch track details]
    C --> D[Python<br/>convert ms to minutes]
    D --> E[(MySQL<br/>spotify_tracks)]
    E --> F[SQL analysis]
```

1. **Extract.** Read a list of Spotify track URLs from a text file, pull out each track ID with a regular expression, and fetch the track details from the Spotify Web API using client credentials.
2. **Transform.** Keep the fields needed for analysis (track name, artist, album, popularity) and convert duration from milliseconds to minutes.
3. **Load.** Insert each track into a MySQL table using a parameterised query, which protects against SQL injection, and handle errors so one bad URL doesn't stop the run.
4. **Analyse.** Query the table in SQL for the most popular track, average popularity, longer tracks, and popularity bands using `CASE WHEN`.

**Security:** API keys and the database password are read from environment variables, so no secrets are stored in the code.

## Data

| Column | Type | Description |
|---|---|---|
| id | INT | Auto-increment primary key |
| track_name | VARCHAR | Track title |
| artist | VARCHAR | Main artist |
| album | VARCHAR | Album name |
| popularity | INT | Spotify popularity score, 0 to 100 |
| duration_minutes | FLOAT | Track length in minutes |

Source: Spotify Web API, for 9 tracks from a list of URLs ([Spotify_tracks.txt](3_data/Spotify_tracks.txt)), covering artists including The Killers, Muse, Taylor Swift, Ed Sheeran and The Police.

## Key insights

- Most popular track: ADD RESULT
- Average popularity: ADD RESULT
- Tracks over 4 minutes: ADD RESULT
- Popularity bands: ADD RESULT

## Output

PASTE A SCREENSHOT OF THE QUERY RESULTS HERE

## Files

- **Python pipeline:** [spotify_api_to_mysql.ipynb](1_python/spotify_api_to_mysql.ipynb)
- **SQL setup and analysis:** [Spotify_analytics.sql](2_sql/Spotify_analytics.sql)
- **Track list:** [Spotify_tracks.txt](3_data/Spotify_tracks.txt)

## What I'd improve next

- Stop duplicates: Mr. Brightside was loaded twice, so I'd add a unique key on the track ID and skip tracks already in the table.
- Scale up from 9 tracks to a full playlist or chart, so the analysis gives meaningful insights.
- Connect the MySQL table to Power BI for a live dashboard.
