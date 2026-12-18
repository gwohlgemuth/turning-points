# Turning Points

**Learn from your own chess games: find the up to three moments where the game turned, think about them yourself, then check the engine.**

▶ **[Open the app](https://turning-points.gwohl.de)** · **[Try the demo](https://turning-points.gwohl.de/?demo)** (famous games, already analyzed)

Free, open source, nothing to install. Runs in your browser and works offline once installed as an app.

[![The demo with the Immortal Game: three turning points, the move still hidden until you have thought about it](docs/demo.png)](https://turning-points.gwohl.de/?demo)

Engines flag dozens of inaccuracies per game, and most of them don't matter. Turning Points shows only the few moves that really changed the outcome, so you study the decisions that cost or won you the game. It is inspired by the training method in [this video](https://www.youtube.com/watch?v=shma5hsckww&t=830s): find the turning points, think about those positions yourself first, and only then check the engine.

In the app:

1. Load your games by Lichess username, or paste a PGN.
2. Stockfish finds the up to three turning points of each game.
3. Look at the position before each turning point and decide what you would play, before you reveal the engine's move.
4. Review those positions again later, so the lessons stick.

Short on time? Click _Reveal all_ to see at once where the game went wrong.

Your games stay in your browser. There is no account and no server. Two devices sync with a file you send yourself.

## How it works

1. Every position of the game is evaluated by Stockfish at a fixed depth.
2. Each evaluation is converted to White's winning chances (0–100 %) using the same logistic model as Lichess. This keeps a swing from +8 to +6 (still winning) from outranking a swing from +0.5 to −1.5 (the game turned).
3. For each move, the change in winning chances is computed. The up to three moves with the largest absolute change are the turning points, listed in game order. Moves that changed the winning chances by less than 10 % are left out, so a clean game can have fewer or none.
4. For each turning point you can jump to the position _before_ the move (where the decision was made) and reveal the engine suggestion only when you want to.

Results stream to the browser position by position, so turning points appear while the analysis is still running.

## Running it locally

Besides the browser version there is a local app that uses a native Stockfish binary: stronger and faster, and games are saved to a folder.

- Frontend: SvelteKit + Svelte 5 (runes)
- Engine: a local [Stockfish](https://stockfishchess.org/) binary, driven over UCI from the SvelteKit server (or Stockfish WASM in the browser version)
- PGN parsing: [chess.js](https://github.com/jhlywa/chess.js)

Install Stockfish, e.g.:

```sh
sudo apt install stockfish        # Debian/Ubuntu (binary at /usr/games/stockfish)
```

or download a binary from <https://stockfishchess.org/download/>.

Then:

```sh
pnpm install
cp .env.example .env              # set STOCKFISH_PATH if stockfish is not on your PATH
pnpm dev
```

| Variable            | Default     | Description                  |
| ------------------- | ----------- | ---------------------------- |
| `STOCKFISH_PATH`    | `stockfish` | Path to the Stockfish binary |
| `STOCKFISH_THREADS` | `2`         | Engine threads per analysis  |

## Browser version

`pnpm build:static` builds a version that runs entirely in the browser, served from the root of a domain (e.g. `https://turning-points.gwohl.de`). Copy the `build` folder to any static host. `wrangler.jsonc` deploys it as a Cloudflare Worker with static assets; with the repository connected in Workers Builds (build command `pnpm build:static`, deploy command `npx wrangler deploy`), every push to `main` deploys it. Differences from the local app:

- The engine is [Stockfish.js](https://github.com/nmrugg/stockfish.js) (lite, single-threaded WASM) in a Web Worker: no install, but weaker and slower than a native binary.
- Saved games and review progress live in the browser's IndexedDB instead of a folder. Delete single games with ✕ in _My games_. _Delete all_ on the Stats page removes all games, notes, review progress, recent games and the open game, but first downloads a backup file that _Load sync file_ brings back.
- To sync two devices (e.g. phone and PC), use _Save sync file_ on one and _Load sync file_ on the other (Stats page). The file holds all games and the review progress; loading it merges them instead of replacing, so syncing back and forth ends in the same state. Send it any way you like, e.g. to yourself in Signal ("Note to Self") or via a cloud drive: on a phone, _Save sync file_ opens the share sheet. On Android, the installed app is a share target: share the file from Signal to _Turning Points_ to load it directly. _Load sync file_ also takes plain PGN files.
- Games are loaded by username from Lichess only, queried directly from the browser. Other games can be pasted or opened as PGN.
- `?demo` (e.g. `https://turning-points.gwohl.de/?demo`) opens a demo with famous games, already analyzed, and notes that fill the Stats and Review pages. It keeps its data apart from your own games; _Analyze your own games_ in the banner leaves it. `pnpm update:demo` re-analyzes the games in `src/lib/demo/games.ts` with the local Stockfish.
- It can be installed as an app (_Install app_ on Android, _Add to Home Screen_ on iOS) and works offline, except for loading games. On iOS the installed app has its own storage, separate from Safari: use a sync file to move saved games.

## Scripts

```sh
pnpm dev       # development server
pnpm dev:static  # development server for the browser version
pnpm build     # production build (adapter-node), run with `node build`
pnpm build:static  # browser-only build (adapter-static)
pnpm update:demo  # analyze the demo games with the local Stockfish
pnpm check     # type checking
pnpm test      # unit tests
pnpm lint      # prettier + eslint
pnpm update:book <path>  # rebuild the opening book from a checkout of lichess-org/chess-openings
```

In development, `/review?due=all` makes every card that is not yet learned due today, so the review can be tried without waiting a day.

## Credits

Chess pieces: "cburnett" set by [Colin M.L. Burnett](https://en.wikipedia.org/wiki/User:Cburnett), licensed under GPLv2+/BSD/GFDL, taken from [lichess](https://github.com/lichess-org/lila/tree/master/public/piece/cburnett).

Browser engine: [Stockfish.js](https://github.com/nmrugg/stockfish.js) by Nathan Rugg and Chess.com, based on [Stockfish](https://github.com/official-stockfish/Stockfish), licensed under the GPLv3.

Opening book: the named openings of [lichess-org/chess-openings](https://github.com/lichess-org/chess-openings), dedicated to the public domain (CC0), stored as hashes of their positions in `src/lib/book/positions.txt`.

Font: [Inter](https://github.com/rsms/inter) by The Inter Project Authors, licensed under the SIL Open Font License 1.1 (see `static/fonts/OFL.txt`).

Built with the help of [Claude Code](https://claude.com/claude-code) (Anthropic).

## License

MIT, see `LICENSE`. The chess pieces, the Inter font and Stockfish.js keep their own licenses (see Credits). The browser version ships all third-party notices in `static/LICENSES.txt`, linked from its footer.
