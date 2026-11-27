# X-Ray Mirror

A browser-based X-Ray Mirror demo using a webcam, Three.js, and MediaPipe face/hand tracking.

## Run it locally

Because the app uses `getUserMedia()` to access the camera, do **not** open `index.html` directly as a `file://` page. Use a local development server or deploy it over HTTPS.

For example, with Python installed:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in a supported browser and allow camera access.

## Publish with GitHub Pages

1. Create a new repository on GitHub (for example, `xray-mirror`).
2. Upload the contents of this folder to the repository root. Make sure `index.html` is at the root, not inside another nested folder.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then press **Save**.
6. Wait for GitHub Pages to publish. Open the HTTPS URL shown in the Pages settings, typically `https://YOUR-USERNAME.github.io/xray-mirror/`.
7. Open that URL in Chrome on your phone, tap **Start camera**, and choose **Allow** when Chrome asks for camera permission.

If the permission was previously blocked: in Chrome, open the site's page info / Site settings, change **Camera** to **Allow**, reload the page, and try again. Also check Android **Settings → Apps → Chrome → Permissions → Camera**.

## Requirements and notes

- Use the published **HTTPS** GitHub Pages address for camera access. `file://` will not work for webcam access.
- The app loads Three.js and MediaPipe from public CDNs and downloads MediaPipe model files when tracking starts, so an internet connection is required.
- Camera access requires the browser to grant permission. Close other apps that may be using the camera if it cannot start.
- The app processes the camera stream in the browser; it does not upload the camera video to a server.
- This is an educational visualization, not a medical device or diagnostic tool. The anatomy is a generic 3D dataset, not a scan of the person using the app.
- Anatomy models: BodyParts3D, © The Database Center for Life Science, licensed under CC Attribution-Share Alike 2.1 Japan. The models are simplified and re-aligned in this project.

## Demo without a camera

Append `#demo` to the page URL to open the built-in demo scene, for example:

`https://YOUR-USERNAME.github.io/xray-mirror/#demo`

The demo still needs internet access to load the 3D engine, but it does not request camera permission.
