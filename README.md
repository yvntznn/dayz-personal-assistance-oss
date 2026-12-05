# DAYZ Personal Assistance

A lightweight, independent freelance workspace built with HTML, CSS and JavaScript. DAYZ brings project organization, cashflow, tasks and notes together in an installable progressive web app.

## Status

Early-stage project derived from a personal freelance workflow. This public edition is local-first; no adoption or download figures are claimed. Cloud sync, client delivery portals and push notifications are experimental reference code, not enabled in this release.

## Run locally

Serve `public/` with a static HTTP server, for example `python -m http.server 8000 --directory public`, then open `http://localhost:8000`. For hosted use, deploy `public/` to a static HTTPS host. No backend credentials are required for the local edition. Browser storage is device-specific; back up important data.

## Features

- Project and payment tracking
- Cashflow, tasks and notes
- Installable PWA with offline shell
- Currency conversion when network access is available

## Roadmap

- Document and test database schema and row-level security
- Restore optional cloud synchronization and client portals securely
- Improve accessibility, automated tests and cross-device reliability

## Contributing

Issues and focused pull requests are welcome. Do not submit real client information, financial records, credentials or private portal links. See SECURITY.md.

## License

MIT, subject to the repository owner's confirmation of rights to the included code and assets.
