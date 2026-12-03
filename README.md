<p align="center"><img src="public/assets/brand/logo.webp" alt="Areographic (AI-generated logo)" width="420" /></p>

# Areographic

Areographic is a browser-based Marswalk simulator. Plan a route using NASA Mars data, then follow it through a helmet display and record observations of potential biosignatures.

**Tech Innovator Recognition** at NASA Space Apps Seoul 2026 (local award), awarded to team navis for the Interplanetary Survival Guide: Martian Map challenge.

**[Try the demo](https://team-navis.github.io/Areographic/)** (desktop browser with WebGL2; press Enter on the start screen).

![Areographic role selection in the Mars habitat](docs/review/areographic-suit/landing.jpg)

## From the habitat to the field

- **Habitat Planner:** Compare terrain and candidate sites on the map, then choose observation tasks for the Cheyava Falls mission.
- **Surface Astronaut:** Follow the route on the helmet display, compare field views with reference imagery and record observations. The planning display receives the completed mission report.

Telemetry and sampling are simulated. The prototype does not detect life or certify a route as safe.

## Documentation

- [Project overview and screenshots](docs/PROJECT.md): technical walkthrough with design intent, mission walkthrough, data, limits and AI disclosure.
- [Project text archive](docs/SUBMISSION.md): the team-authored English project text as saved on 15 November 2026, with links to two pre-submission review captures. It has not been verified against the accepted final submission.
- [Data sources and asset terms](docs/REFERENCES.md) and [team code and documentation license](LICENSE).
- [Deployment](docs/deployment.md) and [development history](docs/DEVELOPMENT-HISTORY.md).

## Run locally

```bash
npm ci
npm run dev
```

Open <http://127.0.0.1:5173/> in a desktop browser with WebGL2. No NASA API key is needed.

```bash
npm test
npm run build
```
