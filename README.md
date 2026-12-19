# GrueBox Local

**Give a coding agent this folder and ask it to build a game room on your computer.** Choose a game you already have, name your players, give them a coach, and watch them learn. The next team can start with a move the last team figured out.

This repository contains the build instructions, data contracts, worked examples and a [browser prototype](prototypes/index.html). Your agent writes the application in a separate folder using your installed tools. There is no installer, bundled game library, hosted account or GrueBox password.

## Give this to your CLI agent

> Start with AGENTS.md in this repository. Build GrueBox Local for me on this machine. Start with one of my games and a player and coach using an available vision model. Keep it on loopback. Use an existing authorized connection, ask before spending money or sending game images to a new service, and leave my original saves alone. Show me a working room, verify a real move, and give me the start and stop commands. Continue with the larger team and library once first play works.

A GitHub URL or a downloaded folder works. If your agent can only read files, download the repository and point it at the extracted directory. A useful shortcut is to include a game path or a Steam title and your preferred provider in the request.

## First play

Aim for about 20 minutes on a prepared machine. A new emulator, model download or unfamiliar desktop game may take longer.

- **Building** — Start with [agent instructions](AGENTS.md). Resume from the app’s own `BUILD.md`.
- **Looking up a detail** — Choose one branch of the [build guide](guide/README.md) or one [data contract](schemas/README.md).
- **Exploring** — Open [the mockup](prototypes/index.html) from a local copy in a browser. Try its tabs without a game or an AI connection.

## Code reuse

You and your agent are free to use, copy, modify and redistribute any GrueBox-owned code published in this repository or on [GrueBox.ai](https://gruebox.ai/), for any purpose, including commercial use. No attribution or separate permission is required. Third-party code, games, fonts and other assets retain their own terms.

See the [UI guide](guide/app/ui.md) for design references and working examples from the site.
