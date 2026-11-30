# Deployment notes

MNSU-CampusEco | Production Verification | November 29, 2026

The README explains how to get the project running on a marker's machine. This
document covers the other question: what would have to change before this ran
anywhere real, and what is configurable without editing code.

It is deliberately honest about what is not production-ready. Everything in
the "Before this could run for real" section is a known gap rather than an
oversight, and naming them is part of the deliverable.

## Configuration

Nothing below is hard-coded. Each setting has a working default so the project
runs with no configuration at all, which is what makes the README's setup
short, but every one can be overridden from the environment.

| Variable                      | Used by                 | Default                     | What it is |
| ----------------------------- | ----------------------- | --------------------------- | ---------- |
| `CAMPUSECO_DB_PASS`           | `api/db.php`            | `CampusEco#Phase3`          | Password for the `campuseco_app` MySQL account |
| `CAMPUSECO_DB`                | `tools/reset-db.cjs`    | `campuseco`                 | Database name |
| `CAMPUSECO_DB_USER`           | `tools/reset-db.cjs`    | `campuseco_app`             | Account the seed is loaded with |
| `CAMPUSECO_DB_PASSWORD`       | `tools/reset-db.cjs`    | `CampusEco#Phase3`          | Password for that account |
| `CAMPUSECO_MYSQL`             | `tools/reset-db.cjs`    | searched                    | Path to `mysql.exe`, which is not on `PATH` in a default Windows install |
| `CAMPUSECO_PHP`               | `tools/stack.cjs`       | searched                    | Path to `php.exe`, same reason |
| `CAMPUSECO_PHP_PORT`          | `tools/stack.cjs`       | `8080`                      | Port the PHP API and pages are served on |
| `CAMPUSECO_NODE_PORT`         | `tools/stack.cjs`       | `3000`                      | Port the telemetry runtime listens on |
| `CAMPUSECO_TELEMETRY_PORT`    | `telemetry/server.js`   | `3000`                      | The same port, read by the runtime itself |
| `CAMPUSECO_ORIGIN`            | `telemetry/server.js`   | `http://127.0.0.1:8080`     | The one origin allowed to read the telemetry stream |
| `CAMPUSECO_API`               | `tools/smoke-test.cjs`  | `http://127.0.0.1:8080`     | Where the smoke test looks for the API |
| `CAMPUSECO_TELEMETRY`         | `tools/smoke-test.cjs`  | `http://127.0.0.1:3000`     | Where the smoke test looks for the runtime |

## Deploying to a server

The three pieces are independent and can move separately.

**1. The database.** Load `db/schema.sql` as a privileged account. It creates
the `campuseco` database, the eight tables, and the `campuseco_app` account
with `SELECT, INSERT, UPDATE, DELETE` and nothing else — no `DROP`, no
`ALTER`, no `CREATE`. The application cannot change its own schema, which is
why `db/seed.sql` uses `DELETE` rather than `TRUNCATE`.

Load `db/seed.sql` with `--default-character-set=utf8mb4`. Without it the
em-dashes in the campus destination names are stored double-encoded and every
destination lookup fails silently.

**2. The PHP API and the pages.** Any web server that runs PHP 8.3 with
`pdo_mysql`, `mbstring` and `openssl` will serve `api/` and the static pages.
The `php -S` server used in development is explicitly not for production —
it is single-threaded and the PHP manual says so.

Point the document root at the repository root so that `pages/*.html` can
reach `../api/*.php`, and set `CAMPUSECO_DB_PASS` in the server environment
rather than leaving the default.

**3. The Node telemetry runtime.** `node telemetry/server.js` has no
dependencies, so there is nothing to install. It needs `CAMPUSECO_ORIGIN` set
to wherever the pages are actually served from, or the browser will refuse to
read the stream. Run it under a process supervisor so it restarts if it exits.

## Verifying a deployment

Run against the deployed hosts rather than localhost:

```sh
CAMPUSECO_API=https://campuseco.example.edu \
CAMPUSECO_TELEMETRY=https://telemetry.campuseco.example.edu \
node tools/smoke-test.cjs
```

55 checks covering all four components. It creates one package and leaves it
delivered, so run `node tools/reset-db.cjs` afterwards on anything that is not
a throwaway environment — or point it at staging only.

The browser suites assume the pages are served at the config's `baseURL` and
are intended for development rather than against a live deployment.

## Before this could run for real

These are known gaps. None of them is hard to close; none of them is in scope
for the course project.

| Gap | What it means | What closing it would take |
| --- | ------------- | -------------------------- |
| No HTTPS anywhere | Session cookies and passwords cross the network in the clear | A TLS certificate and a redirect; the cookie then gets `Secure` and `SameSite` |
| Default credentials in the repository | `campuseco_app` and the three demo accounts have published passwords | Real secrets from the environment, and `api/seed-users.php` deleted rather than shipped |
| `php -S` as the web server | Single-threaded and not written for production traffic | Apache, nginx with PHP-FPM, or similar |
| Sessions in PHP's default file store | Does not survive more than one application server | A shared session store |
| No rate limiting on sign-in | Nothing slows down repeated password guesses | A per-account and per-address attempt counter |
| Telemetry state is in memory | A restart loses current cart positions | They are simulated; a real fleet would report into the database |
| The 0.20 kg per km carbon figure is illustrative | It is a placeholder, not measured emissions | A real emissions factor, and the figure labelled as an estimate in the UI |
| No automated deployment | Setup is manual and documented rather than scripted | A deployment script, and the test suites run in CI on each push |

## Checkpoints

| Tag | What it marks |
| --- | ------------- |
| `phase-1` | Static UI — HTML5 and CSS, no JavaScript |
| `phase-2` | Interactive frontend — JS models, jQuery, responsive, `localStorage` |
| `phase-3` | Server backends and live endpoints — MySQL, PHP, Node, AngularJS |
| `final` | Production Verification complete — the codebase presented at the final |
