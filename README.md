# Minecraft Stats App Store

A minimal CasaOS / ZimaOS v2 app store containing the Minecraft Stats web app.

The published store manifest is at:

<https://cdn.jsdelivr.net/gh/aggthelegoman/minecraft-stats-casaos-store@gh-pages/store.json>

## Add the store

### ZimaOS

1. Open **App Store**.
2. Open **Community store** / **App Store Sources** (gear icon).
3. Click **+** and paste the `store.json` URL above.
4. Save and refresh the App Store page.

### CasaOS

Recent CasaOS/ZimaOS versions share the v2 store protocol and register the same
`store.json` URL. Older CasaOS versions expect a zip source:

<https://github.com/aggthelegoman/minecraft-stats-casaos-store/archive/refs/heads/gh-pages.zip>

If the UI rejects the zip URL on a newer release, use the `store.json` URL instead.

## App

The store currently contains one app:

- **Minecraft Stats** (`com.github.aggthelegoman.minecraftstats`) — leaderboards
  and player pages for Minecraft server stats, with a bundled MariaDB 11.8
  database.

The app image is `ghcr.io/aggthelegoman/minecraft-stats-js:0.1.1` (public,
`linux/amd64` + `linux/arm64`). The web app creates its schema on first start.

## Updating

`.github/workflows/build-store.yml` rebuilds `dist/` on every push to `main` and
publishes it to the `gh-pages` branch. To update the app version, edit
`Apps/MinecraftStats/docker-compose.yml` and push to `main`.

## License

MIT. See `LICENSE`.
