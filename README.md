<p align="center">
  <a href="public/assets/brand/logo.webp#gh-light-mode-only"><img src="public/assets/brand/logo.webp#gh-light-mode-only" alt="Areographic (AI-generated logo)" width="420"></a>
  <a href="public/assets/brand/logo-light.webp#gh-dark-mode-only"><img src="public/assets/brand/logo-light.webp#gh-dark-mode-only" alt="Areographic (AI-generated logo)" width="420"></a>
</p>

# Areographic

Areographic is a browser-based decision support prototype (not a validated service) for potential biosignature observations on Mars: a crew plans a Marswalk in Jezero crater from open NASA data on a habitat display, then carries it out on a helmet HUD.

**Tech Innovator Recognition** at NASA Space Apps Seoul 2026 (local award), awarded to team navis for the Interplanetary Survival Guide: Martian Map challenge.

**[Try the demo](https://team-navis.github.io/Areographic/)** (desktop browser with WebGL2; press Enter on the start screen).

![Areographic role selection in the Mars habitat](docs/review/areographic-suit/landing.jpg)

## From the habitat to the field

- **Habitat Planner:** Compare terrain and candidate sites on the map, then choose observation tasks for the Cheyava Falls mission.
- **Surface Astronaut:** Follow the route on the helmet display, compare field views with reference imagery and record observations. The planning display receives the completed mission report.

Telemetry and sampling are simulated. The prototype does not detect life or certify a route as safe.

## Documentation

- [Project overview and screenshots](docs/PROJECT.md): technical walkthrough with design intent, mission walkthrough, data, limits and AI disclosure.
- [Submission page archive](docs/SUBMISSION.md): the team-authored Summary and Project Details with their eight inline screenshots, extracted unchanged from a saved HTML copy of the submission page.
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
