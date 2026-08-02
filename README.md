# Netflix Clone

A Netflix front-end with real auth behind it — Firebase sign-in gating the whole app, TMDB-driven catalogue rows, and trailer playback.

**[Live demo](https://netflix-clone-lyart-alpha-14.vercel.app)**

## What's actually in it

**Authentication, not a login screen.** Firebase email/password signup and sign-in, with an `onAuthStateChanged` listener at the app root that redirects to `/login` the moment there's no session and back to `/` when there is. Signing up also writes a user record to Firestore. Firebase's error codes are unpacked into readable toasts rather than shown raw — `auth/wrong-password` becomes "wrong password".

**Three routes**, `/`, `/login`, and `/player/:id`, wired with React Router.

**Catalogue rows** pulled from TMDB. The row component takes a category and defaults to `now_playing`, and each card links through to the player for that film's id.

**Wheel-to-scroll carousels.** The rows are horizontally scrollable, and a `wheel` listener maps vertical `deltaY` onto `scrollLeft`, so a normal mouse wheel scrolls a row sideways instead of scrolling the page.

**Trailer playback.** The player route takes the film id, fetches `/movie/{id}/videos` from TMDB, and embeds the first result from YouTube.

## Stack

- React 18, Vite
- Firebase Auth + Firestore
- React Router
- react-toastify
- TMDB API
- Deployed on Vercel

## Running it locally

```bash
git clone https://github.com/Gunnjainn/netflix-clone.git
cd netflix-clone
npm install
```

Create `.env` in the project root — every value is read through `import.meta.env`, so nothing is hardcoded:

```bash
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
VITE_TMDB_TOKEN=
```

`VITE_TMDB_TOKEN` is a TMDB API Read Access Token, from Settings → API.

```bash
npm run dev
```

> Note that `VITE_`-prefixed variables are inlined into the client bundle at build time — they keep secrets out of the repository, but they don't hide them from the browser. A TMDB read token is fine to expose this way. Anything with write access would need a server in front of it.

## What I learnt

The UI is the easy half. The parts that took real thought were the auth guard — getting redirects to settle without flashing the wrong page on load — and realising that a key in a client bundle is a key you've published, no matter how it got there.
