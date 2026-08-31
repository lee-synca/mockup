# A.R.T — Official Website

Website for A.R.T — Anastasia, Rosetta & T‑R3X, Wellington's back-to-back
Pacific Music Award-winning vocal trio.

- **Live site:** https://lee-synca.github.io/mockup/
- **Source:** everything the site serves lives in [`site/`](site/)

## How it deploys

Every push to `main` publishes `site/` to GitHub Pages
([deploy.yml](.github/workflows/deploy.yml)).

## Auto-updating from Spotify (First Thursdays)

[update-releases.yml](.github/workflows/update-releases.yml) runs daily and
runs [`scripts/update-releases.mjs`](scripts/update-releases.mjs), which asks
Spotify for the artist's releases. When a new one appears it:

1. adds a row to the tracklist (cover art, title, year, direct track link),
2. points the "latest drop" card at the new single,
3. commits — which redeploys the site.

Already-known releases are tracked in [`data/releases.json`](data/releases.json).

**One-time setup (needed before the job does anything):**

1. Create a free app at https://developer.spotify.com/dashboard
   (any name; no special settings needed) and copy its *Client ID* and *Client Secret*.
2. Add both as repository secrets:

   ```bash
   gh secret set SPOTIFY_CLIENT_ID
   gh secret set SPOTIFY_CLIENT_SECRET
   ```

Until the secrets exist the job runs and skips harmlessly.

## Still to fill in by hand

- Tour dates in the **On stage** section (`site/index.html`, marked `[DATE]` / `[Venue / Event]`)
- The next-drop date (`[NEXT DATE]`)
- The Apple Music artist URL (marked `TODO`)
- The newsletter form — currently opens an email to management; swap for a
  Mailchimp/Beehiiv embed when one exists.
