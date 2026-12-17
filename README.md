# SeeFood AI — Hotdog or Not Hotdog

A single-file multimodal web app inspired by the classic Silicon Valley gag, powered by Google's Gemini Vision API.

## Features
- **Offline Demo Mode**: Works immediately with four built-in sample cards (Classic Hotdog, Pepperoni Pizza, Street Taco, and a Corndog edge case), complete with simulated confidence, X-ray bounding box, and visual reasoning cues.
- **Live Gemini API Mode**: Toggle to Live mode, paste a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey), and send the base64 image + JSON schema prompt directly from your browser.
- **Flexible Inputs**: Drag-and-drop, file upload, built-in test cards, or live device camera capture.
- **Payload Inspector**: Inspect and copy the exact `generateContent` JSON request and structured JSON response.

## Deploy with GitHub Pages
1. Push `index.html` to the root of a GitHub repository.
2. Open **Settings → Pages** in the repository.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.

