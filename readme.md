# Photo Compare

A minimalist, zero-backend web tool for comparing **2 to 4 photos** side-by-side with automatic alignment, synchronized zoom/pan, and inline EXIF metadata.

## Features

- **Minimalist Workflow**: Single-button launch screen (`Select Image(s)`) with full-window drag-and-drop support.
- **Adaptive Grid Layout**: Automatically arranges **2** (`1×2`), **3** (`1×3`), or **4** (`2×2`) selected photos across the viewport while preserving exact natural aspect ratios.
- **Automatic Image Alignment**: Uses multi-scale Sobel gradient Normalized Cross-Correlation (NCC) with sub-pixel refinement to align photos 2–4 to the first reference photo.
- **Synchronized & Individual Pan/Zoom**:
  - **Auto-Align: ON** — Dragging pans all photos together; scroll wheel zooms all panes simultaneously toward the cursor.
  - **Auto-Align: OFF** — Dragging moves each photo independently for manual positioning.
  - **Double-click** or click **Reset** to restore fit-to-screen zoom and clear manual offsets.
- **Subtle Bottom EXIF Overlay**: Displays filename, resolution, camera, lens, focal length, aperture, shutter speed, ISO, and capture date at the bottom of each photo, highlighting values that differ across shots.
- **100% Client-Side & Private**: Runs entirely in the browser—no images are ever uploaded to a server.

## Quick Start

### Run Locally
Open `index.html` directly in any modern web browser.

### Deploy on GitHub Pages
1. Push `index.html` and `README.md` to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select the `main` branch and `/ (root)` folder, then click **Save**.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

## Tech Stack

- Vanilla HTML5 Canvas & JavaScript (ES2022+)
- [Tailwind CSS](https://tailwindcss.com/) (CDN)
- [exifr](https://github.com/MikeKovarik/exifr) for fast client-side EXIF/HEIC/TIFF metadata parsing
