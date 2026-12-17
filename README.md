# FOCUS//01

A sleek, terminal-inspired Pomodoro timer for focused work. It runs entirely in your browser as a single HTML file—no dependencies, build step, or account required.

## Features

- 25-minute focus sessions, 5-minute short breaks, and 15-minute long breaks
- Circular SVG progress ring
- Start, pause, and reset controls
- Keyboard shortcuts: `Space` to start or pause, `R` to reset
- Session completion alerts generated with the Web Audio API
- Task queue with completion and per-task session counts
- Completed session and task data saved in browser `localStorage`
- Responsive dark interface with neon emerald accents

## Use it

Download [`index.html`](index.html) and open it in a modern browser. Or visit the live GitHub Pages site once Pages is enabled for this repository.

Your tasks and session history are stored locally in your browser.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Space` | Start or pause the timer |
| `R` | Reset the current timer |

Shortcuts are ignored while typing in a text field.

## GitHub Pages

To publish the timer:

1. Push `index.html` to the repository's root.
2. Open the repository's **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)`, then save.
5. Open the Pages URL shown in the settings.

## Privacy

The app has no backend and makes no network requests. Tasks and completed sessions stay in the browser's `localStorage` for this site.

## License

No license is included. Add a `LICENSE` file if you want to specify how others may use, modify, and redistribute the project.
