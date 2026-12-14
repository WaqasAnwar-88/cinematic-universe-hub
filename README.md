# Cinematic Universe Hub

A free, no-build static website based on the supplied Action & Sci-Fi Franchises Master Watch Checklist.

## Features
- Franchise index and individual franchise checklists
- Watch progress saved in this browser using localStorage
- Overall and per-franchise progress indicators
- Search, sort, and format filters
- Individual franchise colour themes
- Background music player with repeat, shuffle, volume, and manual controls
- Import Music lets you load your own audio files; imported tracks are stored in browser IndexedDB

## Music
Playlist metadata is included, but audio files are not bundled in this repository. Add matching audio files inside a folder named `Music` at the repository root, or use the player's Import Music control. Browsers may block autoplay until the visitor interacts with the page.

## Publish with GitHub Pages
1. Open repository Settings.
2. Choose Pages in the left sidebar.
3. Under Build and deployment, choose Deploy from a branch.
4. Select branch `main` and folder `/ (root)`, then Save.
5. Wait for GitHub Pages to publish.

Expected URL: https://wa6426301-hue.github.io/cinematic-universe-hub/

## Privacy and storage
Watch progress and imported music are stored in each visitor's own browser. They do not automatically sync between devices or browsers.
