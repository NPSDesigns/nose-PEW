# Nose PEW — Webcam + Voice Shooter

Aim with your **nose** (tracked by MediaPipe FaceMesh), and say **"PEW"** to fire.  
If Speech Recognition isn't supported, press **Space** to shoot.

## Quick Start
1. Open `index.html` over HTTPS (GitHub Pages recommended) so webcam permissions work cleanly.
2. Click **Start Camera** and **Enable Voice**.
3. If the reticle isn't on your nose, try another **Nose landmark** from the dropdown.

## Deploy to GitHub Pages
- Make a new public repo (e.g., `nose-pew`) and upload `index.html`.
- Settings → Pages → Deploy from a branch → `main` / root.
- Visit `https://<your-username>.github.io/nose-pew/`.

## Notes
- Uses the browser's Web Speech API (`webkitSpeechRecognition` compatible browsers).
- Nothing is recorded; all processing is on-device.
