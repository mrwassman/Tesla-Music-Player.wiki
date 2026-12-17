Welcome to the Tesla-Music-Player wiki!

The goal was to stream music to the Tesla screen and it ended up as a uniquely featured player for the Tesla, or any other browser, plus a light phone application. 

My favorite thing about it is a queue that can be added too and shuffled without interruption. This includes podcasts, so when a podcast is played it is inserted into the queue, immediately played, and then music picks right back up after.

Notable Features
Dual-Layout Design (Tesla & Mobile)
Landscape Touchscreen UI (index.html): Built for Tesla in-car browsers and tablets, featuring a 2/3 Now Playing + 1/3 Up Next Queue split with independent scrolling on each pane. Switching to any browse tab expands the library to 100% full width and hides the queue until you return to Now Playing.

<img width="1565" height="848" alt="image" src="https://github.com/user-attachments/assets/8483f575-e6c7-4762-b3fa-6e4216b8218e" />

Portrait Mobile PWA (mobile.html): Built for one-handed phone use with a fixed bottom navigation bar (Now Playing, Browse, and Queue with a live track-count badge), iOS/Android safe-area padding, a persistent mini-player across Browse/Queue views, and full-screen home-screen installation via manifest-mobile.json and icon.svg. Horizontal swipe supported for switching between buttons.

<img width="517" height="879" alt="image" src="https://github.com/user-attachments/assets/96077ac1-8fe3-455d-9a58-0499b0ce27b4" />

Zero-Dependency Static Deployment: Pure HTML, CSS, and JavaScript connecting directly to any Navidrome or Subsonic API (v1.16.1+) server. Server URL and credentials are configured in-app via the Server modal and stored locally in localStorage.

Background-Safe Dual-Deck Audio Engine
Preloaded Dual <audio> Decks: Automatically preloads the next queued track on a standby <audio> element for instant transitions.

Background Playback Persistence: Uses an in-memory silent PCM WAV unlock on first tap plus a lightweight Web Audio API keep-alive oscillator so Chromium/Tesla browsers maintain audio focus when minimized behind Maps or backgrounded on mobile.

1.2-Second Seamless Handoff: Combines a calculated timer with timeupdate to start the next track 1.2 seconds before the current track ends (fading out the outgoing deck), with automatic single-deck fallback if the standby deck is interrupted on weak cellular connections.

MediaSession Integration: Feeds track metadata, cover art, playback position, Play/Pause, Previous/Next, Seek, and ±15s podcast skip actions to steering-wheel controls and phone lock screens.

Podcast-Aware Controls
Dedicated Podcasts Tab: Lists episodes tagged with the Podcast genre sorted newest-first.

Automatic -15s / +15s Button Swap: Detects when a podcast is playing (by genre tag or playback from the Podcasts tab) and dynamically replaces the Like and Dislike buttons with -15s and +15s skip buttons for fast commercial skipping, reverting automatically to Like/Dislike for music.

Hardware Seek Support: Maps MediaSession seekbackward and seekforward actions to 15-second jumps.

Library Browsing, Metadata & Gestures
Four Browse Views: Browse by Genres (excluding Podcasts), Playlists, Podcasts, or Shuffle Mix (60-track random mix), with Play All, + Queue All, and per-track +Q buttons.

Rich Now Playing Metadata: Displays high-res cover art, title, Artist, Album, Year, and Genre(s) (supporting both multi-genre arrays and single genre tags).

Clickable Artist & Album Navigation: Tap the Artist name to open their discography or tap the Album name to jump straight to its full tracklist.

Horizontal Swipe Navigation: Swipe left or right to cycle through tabs (Now Playing → Genres → Playlists → Podcasts → Shuffle Mix on index.html; Genres → Playlists → Podcasts → Shuffle inside Browse on mobile.html) with built-in guards that ignore vertical scrolling, scrubber drags, and OS edge-back gestures.

Queue Management
Persistent Queue: Saves your active queue and playback index in localStorage across page reloads.

On-Demand Queue Shuffle: Shuffles all upcoming tracks in place while keeping the currently playing song locked at position 1 and immediately re-preloading the new next track.

Quick Queue Controls: Tap any item to jump directly to it, remove individual tracks, or clear the entire queue in one tap.

Music Triage & Playlist Management
Like (Heart): Stars or unstars the current track in Navidrome and syncs starred status automatically when tracks load.

Flag to Add (Flag): One-tap toggle that adds or removes the current track from an auto-created Flagged for Playlist playlist for later organization.

Dislike / Mark for Removal (Thumbs Down): Assigns a 1-star rating in Navidrome, adds the track to an auto-created Marked for Removal playlist, removes it directly from the source playlist if queued from a standard playlist, and skips to the next track.

Live Playlist Membership (On Playlists): Scans and caches playlist membership in the background and displays clickable pills showing every playlist the current track belongs to.

In-App Playlist Editing: Includes an + Add to Playlist modal (toggle membership across existing playlists or create a new one on the spot), a + New Playlist button in the Playlists tab, and a per-track Trash button to remove songs from standard playlists (automatically hidden inside Smart Playlists).