<div align="center">

# 🟩 Wordle

**Responsive, animated Wordle clone for the browser.**

[![CI](https://github.com/jonathan-is-working/wordle-game/actions/workflows/ci.yml/badge.svg)](https://github.com/jonathan-is-working/wordle-game/actions/workflows/ci.yml)
[![Node.js 20.9+](https://img.shields.io/badge/Node.js-20.9%2B-5fa04e)](#install)
[![License: MIT or Apache-2.0](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-blue)](#license)

Guess the five-letter word in six tries, as many games as you like.
Built with Next.js 16, React 19 and TypeScript.

</div>

> [!WARNING]
> **Disclaimer.** This is an independent open-source recreation created for educational and entertainment purposes. It is not affiliated with, endorsed, or sponsored by The New York Times Company or the original creator of Wordle.

## Features

- **The rules you know, done right.** Green, yellow and gray hints handle repeated letters correctly.
- **Every guess lands with a flourish.** Tiles flip, invalid words shake the row, and a win sets off confetti.
- **A new word whenever you want.** 2,315 possible answers and more than 14,000 accepted words ship with the app, so there is no word server.
- **Race the clock on any screen.** A timer runs while you play, with a physical or on-screen keyboard, in light or dark mode.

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
