# Snack Shack

An offline-first snack shack kiosk Progressive Web App for a single Android tablet.

## Technology

- .NET 10 LTS
- Blazor WebAssembly PWA
- IndexedDB for local, persistent application data
- GitHub for source control

The application is designed to continue working without an internet connection after its first successful load and installation. Operational data lives on the tablet, not in GitHub.

## Development

The application project will be added as part of the foundation work. The intended project is a standalone Blazor WebAssembly PWA targeting .NET 10.

## Product decisions

See [Project decisions](docs/project-decisions.md) for the currently agreed requirements and decisions.

## Data safety

Because the operational database is local to the tablet, database export and restore are core requirements. GitHub is not a backup of live kiosk data.
