<div align="center">
  <a href="https://github.com/Pukabyte/trailerfin">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo.png" width="400">
      <img alt="trailerfin" src="assets/logo.png" width="400">
    </picture>
  </a>
</div>

<div align="center">
  <a href="https://github.com/Pukabyte/trailerfin/stargazers"><img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/Pukabyte/trailerfin?label=Trailerfin"></a>
  <a href="https://github.com/Pukabyte/trailerfin/issues"><img alt="Issues" src="https://img.shields.io/github/issues/Pukabyte/trailerfin" /></a>
  <a href="https://github.com/Pukabyte/trailerfin/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/Pukabyte/trailerfin"></a>
  <a href="https://github.com/Pukabyte/trailerfin/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/Pukabyte/trailerfin" /></a>
  <a href="https://discord.gg/vMSnNcd7m5"><img alt="Discord" src="https://img.shields.io/badge/Join%20discord-8A2BE2" /></a>
</div>

<div align="center">
  <p>Automatically manage IMDb trailers for your media library.</p>
</div>

# Trailerfin

Trailerfin is a tool for automatically retrieving and refreshing IMDb trailer links for your media library as the backdrop video.
Instead of downloading the trailer locally, it will create a .strm file that Jellyfin can use to play the video.  
It will check the expiration of the link and only update when the link has expired.

## Features
- Scans directories for IMDb IDs and updates trailer links
- Fetches the latest trailer or video from IMDb
- Prioritizes trailers over clips when both are available
- Maintains an ignore list for movies without trailers
- Continuous monitoring mode for automatic updates
- Configurable via environment variables
- Docker and Docker Compose support
- Robust logging for monitoring and troubleshooting

## Requirements
- Python 3.11+
- Docker (recommended)
- IMDb IDs in your media folder structure
- Make sure Theme videos are enabled in Settings > Display > Libraies per device
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/trailerfin.png">
      <img alt="trailerfin" src="assets/trailerfin.png">
    </picture>

## Setup

### 1. Clone the repository
```sh
git clone https://github.com/Pukabyte/trailerfin.git
cd trailerfin
```

### 2. Configure Environment Variables
Create a `.env` file in the project root with the following variables:

```env
SCAN_PATH=/path/to/your/media
VIDEO_FILENAME=trailer.strm
WORKERS=4
VIDEO_START_TIME=10
```

- `SCAN_PATH`: Directory to scan for IMDb IDs (used with `{imdb-ttXXXXXXX}` folder naming)
- `VIDEO_FILENAME`: Name of the .strm file to update
- `WORKERS`: Amount of workers to use
- `VIDEO_START_TIME`: Start time in seconds for the video (default: 10)
- `TMDB_API_KEY`: Your TMDB API key (required for auto-mapping, get one free at [themoviedb.org](https://www.themoviedb.org/settings/api))
- `MEDIA_DIRS`: *(Optional)* Comma-separated list of media directories for auto-mapping (see below)
- `MAPPING_FILE`: *(Optional)* Path to the mapping file (default: `media_mapping.json`)

### 3. Build and Run with Docker

#### Build the Docker image
```sh
docker build -t trailerfin .
```

#### Run the container
```sh
docker run --env-file .env -v /path/to/your/media:/mnt/plex trailerfin
```

### 4. Using Docker Compose

A sample `docker-compose.yml` is provided:

```yaml
services:
  trailerfin:
    build: .
    container_name: trailerfin
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Etc/UTC
    volumes:
      - /mnt:/mnt # Make sure this directory is where your content can be found in
      - /opt/trailerfin:/app
      - /etc/localtime:/etc/localtime:ro
    restart: unless-stopped
```

Start with:
```sh
docker-compose up -d
```

## Usage

### Manual Run
```sh
python trailerfin.py --dir /path/to/your/media
```

### Continuous Monitoring Mode (Recommended)
```sh
python trailerfin.py --dir /path/to/your/media --monitor
```
This mode will:
- Continuously monitor for new media
- Check for expiring links
- Automatically refresh links before they expire
- Skip movies without trailers
- Run in the background

## Auto-Mapping (no folder renaming required)

If your media folders use a standard `Title (Year)` naming convention (e.g., `Avatar (2009)`) instead of the `{imdb-ttXXXXXXX}` format, you can use the **auto-mapping** feature. It uses the TMDB API to automatically resolve IMDb IDs from your folder names.

### Setup

1. Get a free TMDB API key at [themoviedb.org](https://www.themoviedb.org/settings/api)
2. Add these variables to your `.env`:

```env
TMDB_API_KEY=your_tmdb_api_key
MEDIA_DIRS=/mnt/plex/Movies,/mnt/plex/TV Shows,/mnt/plex/Anime
```

The `MEDIA_DIRS` variable accepts a comma-separated list of your media library root directories. Trailerfin will automatically detect the media type (movie/tv) from the directory name.

### How it works

- On startup (and every ~1 hour), Trailerfin scans each directory in `MEDIA_DIRS`
- For each subfolder, it parses the title and year from the folder name
- It queries the TMDB API to find the matching title, then resolves the IMDb ID
- Results are cached in `media_mapping.json` so TMDB is only queried once per folder
- Folders that already use the `{imdb-...}` naming convention are skipped

### Manual mapping build

You can build or update the mapping manually:

```sh
python trailerfin.py --build-mapping
```

### Editing the mapping

The `media_mapping.json` file can be manually edited to fix incorrect matches:

```json
{
  "/mnt/plex/Movies/Avatar (2009)": {
    "imdb_id": "tt0499549",
    "title": "Avatar",
    "year": 2009
  }
}
```

Set `"not_found": true` to skip a folder, or update `"imdb_id"` to correct a wrong match. Delete an entry to have Trailerfin retry the lookup on next scan.

## Features in Detail

### Ignore List
- Automatically maintains a list of movies without trailers
- Prevents repeated attempts to fetch non-existent trailers
- Stored in `ignored_titles.json`
- Can be manually edited to retry specific movies

### Video Prioritization
- Prioritizes trailers over clips
- Falls back to clips if no trailer is available
- Ensures best quality video content

### Expiration Management
- Tracks expiration times for all links
- Shows remaining time in minutes and seconds
- Automatically refreshes links before they expire
- Maintains state between runs

## Logging
Logs are output to stdout and can be viewed with Docker logs or Compose logs. The logging includes:
- Link expiration times in readable format
- New media detection
- Ignored titles
- Error handling and troubleshooting information

## License
MIT License 