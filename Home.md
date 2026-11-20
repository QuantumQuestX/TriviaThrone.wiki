# TriviaThrone

> **Build better trivia nights.**

TriviaThrone is a modular trivia game server with a browser client. Build and
play games in the browser, run private lobbies, and extend the platform with
game and system mods.

## Find your way around

| I want to...                      | Start here                                        |
|-----------------------------------|---------------------------------------------------|
| Upgrade an existing installation  | [Migration guides](migrations/)                   |
| Move from the 1.0.x line to 2.0.0 | [1.0.x → 2.0.0](migrations/1.0.x-to-2.0.0/)       |
| Update a 2.0.0 installation       | [2.0.0 → 2.0.1](migrations/2.x/2.0.0-to-2.0.1.md) |
| Understand the project layout     | [Project modules](#project-modules)               |

## What makes TriviaThrone modular?

TriviaThrone separates the platform from the content that runs on it:

- **Game mods** provide game types, game creation, and game-specific browser
  interfaces.
- **System mods** provide platform services such as account storage and
  migrations. A system mod is required for a working deployment, and
  installations can provide their own implementation.
- **The platform APIs** define the contracts that games and system services use
  to work with the server.

## Project modules

- `triviathrone-api` — shared game, account, repository, migration, and system
  interfaces.
- `triviathrone-server` — lobbies, authentication integration, and transport.
- `triviathrone-client` — the browser client.
- `triviathrone-mod-system` — discovery and loading of external mods.
- `triviathrone-application` — the executable application that assembles the
  platform.

## Getting started

For a local development checkout, use Java 25 and Node.js/npm:

```sh
./mvnw -pl triviathrone-application -am spring-boot:run
```

The server loads game mods from `mods/games` and system mods from
`mods/system`. Install a compatible system mod and follow its configuration
instructions before starting a production deployment.

## Before upgrading

Always stop the server and back up the application directory, configuration,
uploaded game files, and system-mod data. Keep the previous installation
available until login, game creation, lobby joining, and a complete game have
been tested on the new version.
