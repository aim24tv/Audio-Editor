# Ayesha Digital Audio Studio

A mobile-friendly, browser-based audio editor starter project.

## Features
- Import browser-supported audio files
- Microphone recording (HTTPS required)
- Waveform display and drag selection
- Play, pause, stop, playback volume and speed
- Trim, cut, fade in/out, normalize, amplify, reverse, silence
- Basic threshold noise gate
- Export edited audio as WAV
- Runs locally in the browser; no audio upload/server required

## Deploy with GitHub Pages (Android)
1. Sign in at https://github.com and create a new public repository named `ayesha-digital-audio-studio`.
2. Choose **Add file → Upload files**.
3. Upload `index.html` from this project. You can also upload this README.
4. Commit the changes.
5. Open repository **Settings → Pages**.
6. Under Build and deployment, choose **Deploy from a branch**.
7. Select `main` and `/ (root)`, then Save.
8. Wait for the Pages URL to appear. Open it in Chrome on Android.

## Important limitations
- Browser support determines which source audio formats can be decoded.
- WAV export is included. MP3 export is not included in this starter.
- Noise reduction is a simple threshold gate, not professional spectral denoising.
- Microphone recording requires permission and a secure HTTPS origin.
- Large files may exceed the memory available to a mobile browser.
- Edits are destructive within the current session. Keep your original file.

## Privacy
Audio is processed in the browser and is not uploaded by this static app.
