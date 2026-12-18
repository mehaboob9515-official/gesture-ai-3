# Gesture AI — Render deployment

## What this deployment supports
- Flask website and its HTML/CSS/JavaScript assets.
- Browser webcam capture over HTTPS.
- Server-side MediaPipe gesture recognition and status/action-card updates.

## Important desktop-control limitation
Render runs on a remote Linux server. It cannot control the visitor's Windows mouse,
keyboard, system volume, or display brightness. Those actions require a separate
Windows-local agent connected to the website. This Render package does not claim
that remote desktop control works.

## Deploy on Render
1. Push the contents of this folder to a GitHub repository (the `app.py` file must
   be at the repository root).
2. In Render, choose **New + → Blueprint** and connect that repository.
3. Render reads `render.yaml`; approve creation of the `gesture-ai` web service.
4. Wait for the build to finish. Open the generated `onrender.com` URL.
5. Visit `/health` and confirm it returns `{"status":"ok","service":"Gesture AI"}`.
6. Visit `/live`, allow browser camera permission, and test hand detection.

The browser camera requires HTTPS; the Render `onrender.com` URL provides HTTPS.

## Run locally on Windows
Use Python 3.11. Install the base and Windows requirements:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements-windows.txt
python app.py
```

Open `http://127.0.0.1:5000/live`.

## Notes
- Render is configured with one Gunicorn worker because the current camera and
  MediaPipe state is held in process memory. Multiple workers would have separate
  camera state.
- Free Render services may sleep when idle; the first request after sleeping can
  take time to start.
- Test deployment logs and the live camera before treating the deployment as done.
