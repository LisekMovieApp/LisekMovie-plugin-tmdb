# LisekMovie-plugin-tmdb

TMDB (The Movie Database) metadata provider extension for [LisekMovie](https://github.com/LisekMovieApp/LisekMovie-app), the self-hosted video-on-demand server.

| | |
|---|---|
| Provider key | `tmdb` |
| Covers | Movies, series |
| Status | Full |
| API key | Required: free key from https://www.themoviedb.org/settings/api. The v4 "API Read Access Token" is preferred (it travels in a header); the v3 key works too |
| Fix match ids | `tmdb:603`, themoviedb.org links, or `603` with TMDB picked |

## What it does

Search, details, artwork, cast, collections and age ratings for films and series. For every season: name, overview, year, episode count and its **own poster** (chosen by language: yours, English, no text; then by votes), and for every episode: title, overview, date, runtime, rating and still. An administrator can also list all posters of a season.

Extra data for later (`item_external_metadata`): `videos`, `titles`, `recommendations`, `watch_providers`, `external_links`, `facts`, all in the requests made anyway (`append_to_response`, at most 20 parts).

What every plugin can and cannot do: [docs/WTYCZKI_STAN.md](docs/WTYCZKI_STAN.md) (Polish).

## Terms of the source

Attribution is required: "This product uses the TMDB API but is not endorsed or certified by TMDB." with the logo. Free for non-commercial use ([FAQ](https://developer.themoviedb.org/docs/faq)). Watch providers come from JustWatch and need that name next to them.

## How it plugs in

The crate implements `lisek_plugin_api::MetadataProvider` and is compiled into `lisek-server` as a Cargo path dependency; there is no runtime plugin loading. Clone it **next to** `LisekMovie-app`:

```
LisekMovie/
  LisekMovie-app/
  LisekMovie-plugin-tmdb/
  ...
```

The server lists the provider under **Admin → Plugins**. Turn it on, add the key if it needs one, test the connection, and set its priority, globally or per library. A plugin that is off makes no requests.

## Development

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo deny check licenses sources bans
```

Tests run against a local mock server; nothing calls the real service.

## License

[MIT](LICENSE), like LisekMovie itself.
