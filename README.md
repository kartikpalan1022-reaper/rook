# Rook

A quiet place for a good game of chess. Play a friend, join an open game, or
practice against the computer. No account is needed to play.

**Try it live:** [https://rook-rzychs-preview.freebuff.site](https://rook-rzychs-preview.freebuff.site)

The demo runs on Cloudflare Workers with its own database and realtime service.
Open the link in two browsers to play both sides, or use the computer opponent.

![The Rook lobby, with the chessboard and the new game panel](docs/screenshot.png)

## Features

- Responsive board with drag or click moves, legal move hints, castling,
  en passant and promotion.
- Four time controls: 3 + 2, 5 + 0, 10 + 0 and 15 + 10.
- Public games, private invite links and game codes.
- Move replay, game export and a small practice opponent.
- Optional sign in. Guests keep their games in the browser.
- The server checks every online move and runs the clocks.

## Tech stack

| Part | Choice |
| --- | --- |
| UI | React 19 and TypeScript |
| Build | Vite 8 |
| Server | Hono on Cloudflare Workers |
| Database | Cloudflare D1 (SQLite) |
| Chess rules | chess.js |
| Icons | lucide-react |
| Fonts | DM Sans and Lora, bundled locally |

## Getting started

You need [Bun](https://bun.sh) 1.3 or newer.

```sh
bun install
```

Start the local realtime helper in one terminal:

```sh
bun run dev:realtime
```

Start the app in a second terminal:

```sh
bun run dev
```

Open http://127.0.0.1:5184.

To play both sides, use two browser profiles. Two tabs in one profile are the
same guest. The practice opponent needs no second player.

## Scripts

| Command | What it does |
| --- | --- |
| `bun run dev` | Start the app and local database |
| `bun run dev:realtime` | Start the local realtime helper |
| `bun run build` | Build the site into `dist/` |
| `bun run typecheck` | Check TypeScript types |
| `bun test tests` | Run the game logic tests |

## Project structure

```
src/
  main.tsx            App entry
  styles.css          Colors, type, layout and board animation
  app/
    App.tsx           Lobby, game screens and API calls
    Board.tsx         Board, piece moves and pointer handling
    Piece.tsx         SVG chess pieces
    computer.ts       Practice opponent
  shared/
    game.ts           Rules, history, clocks and outcomes
  worker/
    index.ts          API, guest sessions, D1 and auth
freebuff-realtime/    Local realtime helper for development
public/               Static files
scripts/postbuild.mjs Cleanup for the deploy build
tests/                Game logic tests
```

## How it works

The server checks every online move. A compare-and-set on the game revision
saves the state, clocks and result in one step, so two players cannot overwrite
each other. Realtime messages carry only a revision. Clients fetch the
authoritative state and ignore older revisions. A snapshot fallback repairs a
missed message.

D1 stores the games and a SHA-256 hash of each guest credential. The credential
lives in an HttpOnly cookie. Invites identify a game; they do not allow moves.

## Configuration

Local settings are in `wrangler.jsonc`:

- `APP_ORIGIN` is the site origin used for the same-origin check.
- `DB` is the D1 database binding.
- `REALTIME` is the realtime helper binding.

Sign in is optional. Set `FREEBUFF_CLIENT_ID` and `FREEBUFF_ISSUER` to turn it
on. Without them the app runs as a guest-only room.

## Tests

```sh
bun test tests
```

The tests cover legal moves, clocks, checkmate, castling, en passant,
repetition, promotion and public views.

## Deploy

`bun run build` writes the site to `dist/`. `deploy.json` points at that output.
Any host that runs a Cloudflare Worker with a D1 database and static assets can
serve the app.

## Credits

Chess rules by [chess.js](https://github.com/jhlywa/chess.js). Icons by
[lucide](https://lucide.dev). Fonts by [Fontsource](https://fontsource.org).
