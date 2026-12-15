# ESGAME — FACEIT widgets for OBS

**Live: [esgame.net](https://esgame.net)** · [Русская версия](README.ru.md)

> The source code is in a private repository. This repo is a showcase: what the
> project does, how it is built, and what it looks like.

ESGAME lets streamers put their live FACEIT stats on stream. Pick a widget, enter
a FACEIT nickname, tune the look, and paste the generated link into OBS as a
Browser Source. While you're live, the widget keeps refreshing your ELO, level,
recent results and match stats.

![Home page](screenshots/home.jpg)

## Features

- **Several widget types**, from a one-line ELO badge to a full stats panel:
  ADR, average kills, K/D, K/R, multi-kills, HS%, recent W/L, and regional and
  country rank.
- **Live preview in the generator**: styles, colours, fonts and transparency,
  with CS2 map backgrounds to check how the widget reads in game.
- **One link for OBS**: no install, no account needed.
- **Russian and English UI.**

![Advanced widget generator](screenshots/advanced-gen.jpg)

![Compact widget generator](screenshots/compact-gen.jpg)

## Stack

Next.js · React · TypeScript · Go · Redis · PostgreSQL · Docker · nginx · GitLab CI/CD

## Contact

Cooperation: [adv@esgame.net](mailto:adv@esgame.net)
