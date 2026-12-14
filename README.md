# family-card

The page a shared care card opens to on phones without the iMessage app (Android, Mac, web).

Two kinds of link:

- `#c=<card>`: the whole card rides in the link. Read-only, nothing stored on a server.
- `#s=<token>`: the card lives on the card server. Anyone with the link sees the latest copy and can mark a checklist step done. The page asks for a first name once, keeps it on that phone, and writes it as `doneBy`. You can undo your own steps.

Everything sits after the `#`, which browsers never send to a server. The page logs nothing, loads no third-party scripts, fonts or analytics, and its title is always "Family card".

## Server requirements

The page calls `SERVER_URL` (top of the script in `index.html`, default `http://localhost:8790`). When it moves to the deployed server, change `SERVER_URL` and the `connect-src` in the page's Content-Security-Policy meta tag together, or the browser blocks every call.

The server must:

- `GET /cards/:token` returns `{ card, version }`.
- `PUT /cards/:token` with body `{ card, baseVersion }` returns `{ card, version }`, and answers `409` on a conflict it can't merge. The page then reloads the card and retries once.
- Answer CORS for the `/cards/*` routes only:
  - `Access-Control-Allow-Origin: https://calebnewtonusc.github.io` (exactly that origin, never `*`)
  - `Access-Control-Allow-Methods: GET, PUT`
  - `Access-Control-Allow-Headers: Content-Type`
  - a preflight `OPTIONS` answer with those headers (the PUT sends `Content-Type: application/json`, so the browser always preflights it)
  - no `Access-Control-Allow-Credentials`: the page sends no cookies
- Serve over HTTPS. A GitHub Pages page can't call an `http://` server other than localhost.

A concept by Caleb Newton, not an official Florence app.

All glory to God! ✝️❤️
