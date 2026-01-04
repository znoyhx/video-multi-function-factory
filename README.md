# Video Content Fission Factory (MVP)

A Python-based tool to automatically slice YouTube videos into short clips.

## Project Structure

```text
project_root/
├── core/                  # Core Business Logic (Decoupled from UI)
│   ├── config.py          # Configuration & Paths
│   ├── ingest.py          # YouTube Download (yt-dlp)
│   ├── analyze.py         # Slicing Logic (Fixed Interval / Keyword)
│   ├── process.py         # Video Cutting (FFmpeg)
│   └── types.py           # Data Models
├── app.py                 # Streamlit UI
├── requirements.txt       # Python Dependencies
└── output/                # Generated Clips
```

## Prerequisites

1.  **Python 3.8+**
2.  **FFmpeg**: Must be installed and available in your system PATH.
    *   **Windows**: Download from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/), extract, and add `bin` folder to PATH.
    *   **Mac**: `brew install ffmpeg`
    *   **Linux**: `sudo apt install ffmpeg`

## Setup

1.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```

2.  Run the verification script to check your environment:
    ```bash
    python verify_setup.py
    ```

## Usage

Start the Web UI:
```bash
streamlit run app.py
```

1.  Enter a YouTube URL.
2.  Adjust the "Clip Interval" in the sidebar.
3.  Click "Start Processing".
4.  View and play the generated clips.

## MVP Features
*   Downloads video and metadata from YouTube.
*   Slices video into fixed-duration segments (e.g., every 60s).
*   Generates MP4 clips in the `output/` directory.

## Authentication (Optional)

If YouTube blocks the download (e.g., "Sign in to confirm you’re not a bot"), you need to provide your browser cookies.

1.  **Export Cookies**:
    *   Install a browser extension like **"Get cookies.txt LOCALLY"** (Chrome/Firefox).
    *   Go to YouTube and ensure you are logged in.
    *   Click the extension to export cookies as `cookies.txt` (Netscape format).

2.  **Configure Project**:
    *   Place the `cookies.txt` file in the **root directory** of this project (next to `app.py`).
    *   The application will automatically detect and use it.

## Troubleshooting
*   **FFmpeg not found**: Ensure `ffmpeg` command works in your terminal.
*   **YouTube Auth Error**: Follow the "Authentication" steps above to add `cookies.txt`.
