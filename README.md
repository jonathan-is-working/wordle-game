<div align="center">

# 🟩 Wordle

**One word a day not enough? Play as many as you like.**

[![CI](https://github.com/jonathan-is-working/wordle-game/actions/workflows/ci.yml/badge.svg)](https://github.com/jonathan-is-working/wordle-game/actions/workflows/ci.yml)
[![Node.js 20.9+](https://img.shields.io/badge/Node.js-20.9%2B-5fa04e)](#install)
[![License: MIT or Apache-2.0](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-blue)](#license)

A Wordle clone for the browser: guess the five-letter word in six tries.
Built with Next.js 16, React 19 and TypeScript.

<img src="assets/demo.gif" width="420" alt="A Wordle game in dark mode: after two guesses with green, yellow and gray tiles, the player types PLANT, the tiles flip to green one by one, and a Winner screen appears with confetti and the solve time.">

</div>

> [!WARNING]
> **Disclaimer.** This is an independent open-source recreation created for educational and entertainment purposes. It is not affiliated with, endorsed, or sponsored by The New York Times Company or the original creator of Wordle.

## Features

- **One more game** - finish a word and start the next right away.
- **Wins that feel like wins** - tiles flip, bad words shake, confetti falls.
- **Race your own clock** - time each word, then share your time.
- **Play where you are** - physical or on-screen keyboard, light or dark.

## Install

You need Node.js 20.9 or later and [pnpm](https://pnpm.io) (CI uses pnpm 10).

```sh
git clone https://github.com/jonathan-is-working/wordle-game.git
cd wordle-game
pnpm install
pnpm dev
```

## Use it

Open [http://localhost:3000](http://localhost:3000) and click **Play Now**. After a game, **Share Score** copies your solve time and the page link to the clipboard.

2,315 possible answers and more than 14,000 accepted words ship with the app, so there is no word server. The hints handle repeated letters correctly.

The app includes Vercel Analytics for deployments on Vercel.

## Commands

| Command | What it does |
| :--- | :--- |
| `pnpm dev` | Start the development server |
| `pnpm build` | Build for production |
| `pnpm start` | Serve the production build |
| `pnpm lint` | Run ESLint |
| `pnpm typecheck` | Run the TypeScript checks |

## Contributing

Issues and pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) has the local checks and guidelines.

## License

[MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
