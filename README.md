# YT Downloader

YT Downloader is a local YouTube video and playlist downloader with a React web interface and a FastAPI backend. It uses `yt-dlp` to retrieve media metadata, select a requested quality, download content, and merge video and audio with FFmpeg.

## Overview

The project provides two ways to download YouTube media:

- An interactive command-line downloader in `main.py`
- A browser-based interface with live download progress, powered by `server.py`

The web application lets users enter a YouTube URL, inspect video or playlist metadata, choose 720p, 1080p, or the best available quality, select an output directory, and monitor the download status.

## Features

- Fetch video or playlist metadata without downloading
- Download 720p, 1080p, or the best available format
- Download a single video or an entire playlist
- Merge separate video and audio streams into MP4
- Display download speed, ETA, and completion percentage
- Provide live progress through polling or a Server-Sent Events endpoint
- Keep an in-memory list of recent download results in the browser
- Provide an interactive command-line interface

## Tech Stack

### Backend

| Technology | Purpose |
| --- | --- |
| Python | CLI and API runtime |
| FastAPI | HTTP API |
| Uvicorn | ASGI development server |
| yt-dlp | Metadata extraction and media downloading |
| FFmpeg | Audio/video merging and format conversion |
| Pydantic | Request data validation |

### Frontend

| Technology | Purpose |
| --- | --- |
| React 19 | User interface |
| Vite 8 | Development server and production bundling |
| Tailwind CSS 4 | Utility-based styling |
| PostCSS | CSS processing |
| ESLint | JavaScript linting |

## Project Structure

```text
.
├── main.py                 # Interactive command-line downloader
├── server.py               # FastAPI backend and download job manager
├── ytdownload.jsx          # Standalone React component variant
└── yt-frontend/
    ├── package.json        # Frontend dependencies and npm scripts
    ├── vite.config.js      # Vite configuration
    ├── tailwind.config.js  # Tailwind content configuration
    ├── postcss.config.js   # Tailwind PostCSS configuration
    ├── index.html
    └── src/
        ├── main.jsx        # React entry point
        ├── App.jsx         # Main web application
        ├── index.css       # Tailwind import
        └── App.css         # Additional component styles
```

`ytdownload.jsx` is a standalone component variant and is not imported by the current Vite application. The running frontend entry point is `yt-frontend/src/main.jsx`.

## Prerequisites

Install the following before setup:

| Requirement | Notes |
| --- | --- |
| Python 3 | Python 3.12 or newer is recommended |
| Node.js | Vite 8 requires Node.js `^20.19.0` or `>=22.12.0` |
| npm | Included with Node.js |
| FFmpeg | Required for merging downloaded video and audio streams |

The CLI script attempts to install `yt-dlp` automatically if it is missing. The FastAPI backend does not perform dependency installation, so install its Python packages explicitly.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/pamal29/yt_download.git
cd yt_download
```

### 2. Set up the Python backend

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install fastapi "uvicorn[standard]" yt-dlp
```

On Windows, activate the virtual environment with:

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install FFmpeg

Verify FFmpeg is available on your system:

```bash
ffmpeg -version
```

If it is not installed, install FFmpeg with your operating system's package manager and ensure `ffmpeg` is available in `PATH`.

### 4. Install the frontend

```bash
cd yt-frontend
npm ci
cd ..
```

## Environment Variables

This project does not currently require environment variables or `.env` files. The backend address is configured directly as `http://localhost:8000` in `yt-frontend/src/App.jsx`, and the backend CORS configuration allows requests from ports `5173` and `3000`.

## Running the Application

### Development

Start the FastAPI backend from the repository root:

```bash
source .venv/bin/activate
uvicorn server:app --reload --port 8000
```

On Windows, activate `.venv` first, then run:

```powershell
uvicorn server:app --reload --port 8000
```

In a second terminal, start the frontend:

```bash
cd yt-frontend
npm run dev
```

Open the Vite URL printed in the terminal, normally `http://localhost:5173`.

The backend root endpoint is available at `http://localhost:8000`.

### Command-line downloader

From the repository root:

```bash
python main.py
```

Enter a video or playlist URL, choose a quality, and provide an output directory when prompted.

### Production build

Build the frontend:

```bash
cd yt-frontend
npm run build
```

The generated static files are written to `yt-frontend/dist`.

Preview the production frontend locally:

```bash
npm run preview
```

For a production deployment, run the FastAPI application with a production ASGI server and configure the frontend API address and CORS origins appropriately.

## API Endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/` | Backend health/status response |
| `POST` | `/fetch` | Fetch video or playlist metadata |
| `POST` | `/download` | Start a background download job |
| `GET` | `/progress/{job_id}` | Read a job's current progress |
| `GET` | `/progress/{job_id}/stream` | Stream progress with Server-Sent Events |

## Screenshots

Screenshots are not included in the repository. A suitable screenshot or short demo can be placed here:

```text
![YT Downloader interface](docs/screenshots/home.png)
```

## Output Location

By default, backend downloads are saved to `Downloads/YT_Downloads` under the current user's home directory. The web interface includes an editable save-location field and the initial value is Windows-specific in the current frontend source.

Before using the web interface on macOS or Linux, update the save-location field to a valid path on that system. On Windows, the field can use a path such as:

```text
C:\Users\<username>\Downloads\YT_Downloads
```

## Future Improvements

- Move the backend API URL and default output directory to environment configuration
- Add persistent download history and job state
- Add Python dependency and environment manifests for reproducible setup
- Add configuration for additional CORS origins and production deployments
- Add automated backend and frontend tests

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a focused feature branch.
3. Make and test your changes.
4. Run frontend checks with `npm run lint` and `npm run build`.
5. Open a pull request with a clear description of the change.
