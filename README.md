# Thapar Study OS

A browser-based study planner designed for Thapar Institute of Engineering & Technology students.

## Features

- Weekly timetable with manual entry and PDF/image extraction (Gemini or Groq vision key required).
- Deterministic study scheduling around classes, deadlines, breaks, and daily study limits.
- Subject priorities, task tracking, completed-session history, streaks, and progress charts.
- Pomodoro timer, browser notifications, calendar (.ics) export, and JSON backup/restore.
- Moodle integration with three fallback levels: Moodle REST API through a Cloudflare Worker, Moodle calendar URL, or manual ICS import.
- Optional AI study companion with configurable Gemini, Groq, OpenRouter, OpenAI, and xAI provider order.
- Local-first storage; credentials and study data are kept in the browser.

## Project status

The application source and automated test suite have been built and tested locally. Repository publishing is in progress. Moodle connectivity and AI providers require the student's own credentials and cannot be validated against Thapar's live LMS from a public build.

## Run locally

Serve this folder over HTTP rather than opening index.html directly:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Tests

```bash
npm test
```

## Deploy to GitHub Pages

1. Push the complete project files to the repository's main branch.
2. In GitHub, open **Settings → Pages**.
3. Choose **Deploy from a branch**, select main and /(root), then save.
4. Wait for the Pages deployment to complete.

## Moodle proxy

See [Moodle API and Worker setup](docs/MOODLE_API.md). The Cloudflare Worker is restricted to lms.thapar.edu; set its allowed origin to the exact GitHub Pages origin before deploying. Never commit Moodle tokens or AI API keys.

## AI providers

See [AI provider setup](docs/AI_PROVIDERS.md). API keys are configured locally in the app's Settings and should never be committed.

## Privacy

This is a local-first browser app. If you connect an AI provider, prompts and selected course context may be sent to that provider. Review its current data handling terms before sending private academic information.