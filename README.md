# Face Detection with TensorFlow.js

A browser-based proctoring tool. It reads your webcam, finds faces in real time and
draws a box around each face, with red dots on the key points (eyes, nose, mouth, ears).
Everything runs in the browser, and no video is sent to a server.

## How it works

- `react-webcam` streams the camera at 640×480.
- Every 100 ms, the current frame goes to the **MediaPipe Face Detector** through
  `@tensorflow-models/face-detection` ([src/utils/detect_faces.js](src/utils/detect_faces.js)).
- The detected boxes and key points are drawn on a `<canvas>` placed over the video
  ([src/components/access_webcam.jsx](src/components/access_webcam.jsx)).
- The model loads once from the jsDelivr CDN, with a 5-second timeout.

## Tech stack

React 18, Vite, Tailwind CSS, TensorFlow.js (WebGL backend), MediaPipe Face Detection.

## Run it

```bash
npm install
npm run dev
```

Open the URL Vite prints (usually http://localhost:5173) and allow camera access.
You need an internet connection the first time, so the model can load from the CDN.

## Possible next steps

- Warn when no face, or more than one face, is in view, which is the core of a proctoring check.
- Use `requestAnimationFrame` instead of a fixed 100 ms interval.
