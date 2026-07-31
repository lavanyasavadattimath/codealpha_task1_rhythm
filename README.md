# Glass Beats Player

Create a modern, visually stunning Music Player Web App using HTML, CSS, and JavaScript (single file or three separate files). Follow these specifications:

Design & Theme

Dark glassmorphism UI: frosted-glass player card with soft shadows, rounded corners (20px+), and a subtle gradient background (e.g., purple-to-blue or animated gradient blob background).

Smooth hover/press animations on all buttons (scale + glow effect).

Rotating album art (like a vinyl disc) that spins while the song plays and pauses when paused.

Responsive design — looks great on both desktop and mobile.

Core Features

Display song title, artist name, and album art dynamically.

Play / Pause button with icon toggle (using an icon font or inline SVG).

Next and Previous track buttons.

Progress bar that:

Updates in real time as the song plays.

Shows current time and total duration.

Is clickable/draggable to seek to any point in the song.

Volume control slider with a mute/unmute icon toggle.

Use the HTML5 <audio> element and JavaScript's Audio API to control playback.

Bonus Features
7. Playlist panel (toggle open/close) showing all songs with thumbnail, title, artist — clicking a song loads and plays it.
8. Autoplay next song automatically when the current one ends.
9. Highlight the currently playing song in the playlist.
10. Add a subtle equalizer animation (bars bouncing) next to the currently playing song.

Technical Requirements

Use an array of JS objects for songs: { title, artist, src, cover }.

Use localStorage (optional) to remember last played song/volume.

Keep code clean, commented, and organized into functions (playSong(), updateProgress(), nextSong(), prevSong(), etc.).

Use Google Fonts (e.g., Poppins or Inter) for typography.

Use Font Awesome or SVG icons for controls.

Make the final result look like a premium music streaming app (Spotify/Apple Music inspired), not a basic HTML player.

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/531b0ff9-bba3-407c-af26-9d36116e1176).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
