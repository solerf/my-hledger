# my-hledger

Web viewer and CLI for an [hledger](https://hledger.org) journal.

- `app/`: web UI (`my-hledger-app`), see [app/README.md](app/README.md)
- `cli/`: CLI that runs the web UI and CSV imports in Docker, see [cli/README.md](cli/README.md)
- `data/`: journal, CSVs and rules (gitignored)

Needs Docker and Go 1.26.5+. pnpm is only needed to run the app without Docker.
Run all commands from the repo root.

## Build

```sh
./docker_build Dockerfile-hledgerapp   # image `hledger-app`: the web UI
./docker_build Dockerfile-hledger      # image `hledger`: used by `import` and the stock UI
./install_cli.sh                       # installs `my-hledger` into Go's bin dir
```

The CLI's help text calls it `my-hledger-cli`, but the installed binary is `my-hledger`.

## Start the web UI

```sh
my-hledger run-web -j 2026.hledger.journal
```

Then open http://localhost:8081.

| Arg | Default | Description |
|---|---|---|
| `-j`, `--journal` | required | Journal file name inside the data dir (no path) |
| `-d`, `--data` | `data` | Host directory holding the journal |
| `-p`, `--port` | `8081` | Host port |
| `-D`, `--detach` | off | Run in the background; stop it with `docker stop <container id>` |
| `--image` | `hledger-app` | Docker image to run |

The port is published on all network interfaces and the app has no login.

## Import a CSV

```sh
my-hledger import -j data/2026.hledger.journal data/import.temp.csv --dry-run
my-hledger import -j data/2026.hledger.journal data/import.temp.csv
```

If transactions were imported, the CSV is cut back to its header line.

| Arg | Default | Description |
|---|---|---|
| `<csv>` | required | Path to the CSV, under the data dir; `<csv>.rules` is used if it exists |
| `-j`, `--journal` | required | Path to the journal, under the data dir |
| `-d`, `--data` | `data` | Host data directory |
| `--image` | `hledger` | Docker image to run |
| `--no-backup` | off | Skip the `.BKP` copy of the journal |
| `--dry-run` | off | Write the translated CSV and print the command, without importing |

## Last entry for an account

```sh
my-hledger last-entry -j data/2026.hledger.journal assets:n26:main
```

| Arg | Default | Description |
|---|---|---|
| `<account>` | required | Full account name, exact match |
| `-j`, `--journal` | required | Path to the journal |

## Start the stock hledger-web UI

```sh
./run_hledger_web.sh -h "$PWD/data" -j 2026.hledger.journal -d
```

Then open http://localhost:5000. This replaces any existing `c_hledger` container.

| Arg | Default | Description |
|---|---|---|
| `-h` | required | Absolute path of the host data directory |
| `-j` | required | Journal file name inside that directory |
| `-d` | off | Run in the background; stop it with `docker stop c_hledger` |

## Run the app without Docker (development)

The app needs an hledger-web on port 5000; the stock UI above works for that.

```sh
cd app
pnpm install   # first time only: copies the JS deps to assets/vendor
go run .
```

To build a binary instead: `go build -o my-hledger-app .`

| Arg | Env | Default | Description |
|---|---|---|---|
| `--bind` | `APP_BIND` | `0.0.0.0:8081` | Address to serve on |
| `--assets-dir` | `APP_ASSETS_DIR` | `assets` | Static assets directory |
| `--hledger-web-url` | `HLEDGER_WEB_URL` | `http://localhost:5000` | hledger-web base URL |
