# PlacardPilot Pro
> Stop getting your hazmat loads rejected at the terminal because some guy slapped the wrong diamond on the trailer.

PlacardPilot Pro is an early-stage compliance tool for LTL freight carriers who need to get DOT hazmat placarding right before the truck leaves the dock. The concept: ingest a bill of lading, cross-reference PHMSA's hazmat table, and surface the correct placard requirements for the load — before it rolls. This is a prototype exploring whether that workflow can be made fast and reliable enough for real dock environments.

## Features
- Bill of lading ingestion to identify hazardous materials on a shipment
- Lookup against PHMSA's hazardous materials table to determine placard requirements
- Per-trailer placard guidance surfaced for dock crew review
- Basic compliance flag when required placarding is missing or mismatched

## Integrations
None yet.

## Architecture
The project is a single-application prototype. Core logic centers on parsing shipment data and matching it against PHMSA hazmat classification rules to produce placard recommendations. No external services or persistent data layer are wired up at this stage.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT