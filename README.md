# GarterPass DOT
> ESA reptile relocation compliance for highway projects — without the shared spreadsheet

GarterPass DOT is an early-stage prototype for managing Endangered Species Act reptile relocation workflows on road construction projects. It's aimed at state DOTs and highway contractors who currently track ESA survey and relocation data in ad-hoc spreadsheets, and need audit-ready documentation when USFWS or legal review comes knocking.

## Features
- Field survey log for recording reptile observations, capture events, and relocation actions
- GPS-based corridor mapping to define project boundaries and flag sensitive habitat zones
- USFWS permit tracking tied to specific survey events and project segments
- Audit-ready evidence package export for compliance review and litigation support
- Project-level dashboard showing survey coverage and open compliance items

## Integrations
None yet.

## Architecture
This is a single-application prototype with a simple client-side interface for data entry and map display. Data is stored locally for now; no backend, database, or external API connections are wired up. The GPS mapping layer is scaffolded but not yet connected to live location services.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT