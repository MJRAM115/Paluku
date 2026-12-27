# Paluku – Daily English

A lightweight, mobile-friendly English speaking practice app for Telugu speakers.

## Features

- 14 beginner lessons covering everyday conversations, college, travel, study and interview preparation
- English phrases, Telugu meanings, pronunciation guidance and word explanations
- Listening practice with adjustable browser text-to-speech speed
- A one-minute speaking challenge and interactive quizzes
- Saved phrases, missed-answer revision and progress tracking
- Configurable Telugu support, with automatic reduction after strong quiz results

## Run locally

No installation or build is required. Serve the `dist` directory with any static web server.

```sh
python -m http.server 8000 --directory dist
```

Open http://localhost:8000 in a browser.

## Hosting

Use a static-site hosting service with `dist` as the publish directory. There is no server, database, or API key required.

## Data and audio

Progress is stored using browser localStorage. It stays on that browser and is not automatically synchronized between devices. Audio uses the browser's speech synthesis feature, which depends on available voices. The speaking challenge is a timer-based exercise and does not record or grade your speech.

The 14 lessons can be extended by updating `dist/data.js` and the lesson navigation in `dist/app.js`.
