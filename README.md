# Reel Consensus

Pick a movie together. Everyone nominates up to 4 films, rates every film out of 5 stars in secret, and gets one veto. The film the group is most excited about wins, and ties at the top go to a head-to-head vote-off.

One page (`index.html`), no build step. It's hosted on GitHub Pages, with data in the **gg-mini-crossword** Firebase project (Firestore collection `reelconsensus_rooms`).

## How a movie night runs

1. **Host** opens the site and taps **Start a new movie night**. They get a 5-letter code.
2. **Invite** others by tapping the 🎟️ Code button (copies or shares a link) or the ▦ QR button. Each person types their name. Nobody needs an account.
3. **Nominate.** Each person adds up to 4 films, and duplicates merge automatically. Anyone can tap **Lock the shortlist & start voting** when everyone's ready.
4. **Vote & veto.** Each person privately rates every film 1–5 stars and may use their one veto. A single veto knocks a film out.
5. **Results** appear automatically once everyone has voted. Anyone can also tap **Reveal now** to skip a straggler. The remaining films are ranked by average stars.
6. **Vote-off.** If films tie at the top, everyone picks one of them. If it's still level, there's a second round, and after that the "Popcorn Draw" picks at random. Every device shows the same draw result.

People can rejoin from another device by tapping their name on the join screen.

## Setup

### Firestore rules (one-time)
Firebase console → gg-mini-crossword → Firestore Database → **Rules**. Paste the block from `firestore-rules-snippet.txt` inside the existing `match /databases/{database}/documents { … }` block, without removing anything, then click **Publish**.

### Film search, posters and trailers (optional)
Without a key, people type film titles in by hand and the Trailer button opens a YouTube search. To switch on search:
1. Create a free account at https://www.themoviedb.org, then go to Settings → API and request a key (Developer, personal use).
2. Paste either the **API Key** or the **API Read Access Token** into `TMDB_KEY` near the top of the script in `index.html`.

### Try it without Firebase
Add `?demo` to the URL, e.g. `index.html?demo`. Everything is stored in your browser only. Open several tabs to play as different people.

## Notes
- Votes are hidden in the app until everyone is done. Someone technical could still read the raw database, so it's fine for family use but not for anything secret.
- This product uses the TMDB API but is not endorsed or certified by TMDB.
