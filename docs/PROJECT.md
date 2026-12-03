# Areographic: Project overview

Areographic is a browser-based Marswalk prototype by team navis. It was built for the Interplanetary Survival Guide: Martian Map challenge at NASA Space Apps Seoul 2026 and received the local Tech Innovator Recognition. This overview adapts the project description for this repository; it is not a copy of the final submission.

## Design intent

Scientific maps help a crew decide where to go. In the field, the crew also needs to know what to look for, what to decide, and what to record. Areographic connects a map-based habitat planner to a first-person helmet display so the same mission can be planned, carried out and reviewed.

## What it does

The demo runs in one 3D world at Jezero crater, on the Perseverance drive path. You pick one of two roles.

- **Habitat Planner.** Sits at the habitat display inside the crew's habitat. The display opens the team's habitat planning display (`pad/pad.html`): a route map on NASA Mars Trek tiles with a 160 m grid of data layers (minerals, geology, slope, comm link line of sight, rock cover). The planner compares candidate sites by science value and astronaut safety factors and plans the route.
- **Surface Astronaut.** Walks through the habitat (`WASD`, mouse drag or arrow keys), passes the airlock and starts a Marswalk. A heads-up-display (HUD) projected on the spacesuit's helmet visor shows the route, destination, oxygen, turnaround time (latest return start), alerts and a minimap. The astronaut rides the rover along the route, gets off at the destination and works through arrive, task, record and return. At the destination, point-of-view images and planned outlines on the visor (POV match) show what to expect. The astronaut takes photos, records voice memos and checks the rock against an observation checklist (layering, grains, sorting, veins, spots, non-biological explanation). The HUD has no mouse targets. It uses suit-style keys (`1`, `2`, `3`, `M`, `W`/`S` auto-advance) and `V` (hold) for a voice memo.

### One mission end to end: Cheyava Falls

The planning display and the 3D Marswalk share one representative mission (menu item "Cheyava mission (3D)" on the planning display).

1. **Why.** The display lists the NASA material behind the site (WATSON image PIA26368, PIXL map PIA26640, the 2025-09-10 "potential biosignature" release, the sol 1215 Hazcam workspace, HiRISE terrain, the rover traverse) and marks each as observation, published analysis, measured, estimate or simulated.
2. **Plan.** The planner chooses the on-site tasks. Mission ID, plan version, route (the 3D route at its Mars latitude/longitude), travel assumption, task minutes, turnaround time and oxygen at return are the 3D mission's own values. The selected tasks inform the field task list and mission budget.
3. **Carry out.** The astronaut receives the same plan on the HUD, rides out, works through the task cards, collects a mock sample and returns.
4. **Results.** The display's monitor reads the 3D mission (phase, clock, oxygen, position). Observation answers including "Can't tell", the POV match result, the sample record and the end report are associated with the mission; the field report can be reviewed in the planning display.

The other candidate sites on the planning display run in its own 2D simulator, which is a separate scenario and is labelled as such. All of this happens inside one browser page; there is no server.

## NASA data used

Data from multiple NASA science missions, pre-downloaded and bundled as static files. The 3D demo makes no live NASA API calls. Full identifiers, processing and use conditions are in [Data sources and asset terms](REFERENCES.md).

- **Topographic and optical:** Mars 2020 Terrain Relative Navigation HiRISE DTM (1 m) and orthoimage (25 cm), CTX DTM (20 m) and orthoimage (6 m) mosaics (USGS Astrogeology; HiRISE and CTX on Mars Reconnaissance Orbiter).
- **Perseverance (Mars 2020):** MMGIS waypoints (sols 1171 to 1220) and the real traverse (sols 1175 to 1185), used as the route; sol 1215 front Hazcam and sol 1176 Navcam terrain meshes from the PDS Imaging Node; WATSON image PIA26368; Raw Images metadata for two WATSON frames, used to estimate sampling-point positions.
- **Published analysis (shown as reference, not our analysis):** PIXL mineral map PIA26640, the NASA rock sample list, and the NASA release of 2025-09-10 on a "potential biosignature".
- **Planning display:** NASA Mars Trek map tiles, loaded at runtime. Grid layers derived by the team's data work from CRISM (clays, carbonates), USGS geologic map SIM3464, DEM (slope, line of sight) and THEMIS thermal inertia (rock cover). Product IDs and processing records for the grid sources are not yet confirmed.

## Limits and simulated parts

- **Measured (archived observations):** terrain, orthoimages, rover waypoints and traverse, Hazcam/Navcam meshes, PIA26368.
- **Estimated (our calculation):** sampling points A and B (from raw camera metadata, not official target coordinates), route length and slope.
- **Simulated:** mission clock, astronaut position and speed, oxygen, dose, comm loss, alerts, the simulated partner's responses, and the weather and alert scenarios in the planning display. Nothing is live.
- **Not connected:** live Mars weather, space weather (DONKI), spacesuit sensors and comm link line of sight. The screen shows them as not connected.
- **Visual only:** the habitat, the team's Areographic spacesuit (static model with an empty helmet, no rigging, not a real suit design), the NASA Mark III comparison/fallback, the procedural planner and rover (fictional, not Perseverance), rocks, sky and colour tinting of greyscale images.
- The project does not detect or judge life and performs no new instrument analysis. The "exploration priority" grid in the planning display ranks where to explore from layered data. It is not a detection or a probability of life. The Perseverance traverse was driven by a rover. It is not verified as safe for a walking astronaut or a crewed rover.
- Tested on desktop. Mobile controls and low-end GPU performance are not verified. Voice memo needs HTTPS or localhost and a microphone. Real microphone recognition has not been tested on a device.

## Screenshots

These are existing application captures, not images from the submission deck. The Areographic logo and suit design use AI-generated source artwork; see the disclosure below.

| Role selection | First-person habitat view |
| --- | --- |
| ![Select the planner or astronaut inside the habitat](review/areographic-suit/landing.jpg) | ![First-person view of the habitat and planning display](review/areographic-suit/first-person.jpg) |

[Suit close-ups and technical review](areographic-suit.md)

## AI use

- The team used Claude as an AI coding assistant.
- The HUD design kit (`public/assets/hud/`) and the Areographic logo were generated by the team with OpenAI image generation (ChatGPT). We only resized and converted them. The logo carries a visible "AI-generated" label and the HUD shows a fixed "HUD artwork: AI-generated" label. Four line icons (destination, habitat, partner, return) were written as SVG code with Claude in the kit style.
- 3D models made earlier with the AI 3D service EVOVA were removed from the repository on 2026-11-15. They are not in this repository or the deployment.
- The new Areographic suit was developed from the team's approved generated reference using local TRELLIS.2 reconstruction and Blender/Python refinement. Its face was removed, the visor separated, and the mesh/textures optimized. Source and limits: [model provenance](../public/models/areographic/provenance.json).

## License

Code and documents written by the team are under the [MIT License](../LICENSE) (Copyright © 2026 team-navis). Other material in the repository is not MIT. It keeps its own terms.

- **AI output made by the team:** HUD design assets and the Areographic logo (OpenAI image generation; under the OpenAI Terms of Use the output belongs to the user). The terms of the generation tool also apply.
- **NASA, JPL and USGS material** (terrain mosaics, rover traverse and waypoints, Hazcam and Navcam meshes, images PIA26368 and PIA26640, Mars Trek map tiles in the planning display): follows each agency's public media guidelines (give credit, do not imply endorsement) and the USGS citation request. It is not under a Creative Commons license. The Mark III spacesuit model from NASA 3D Resources also follows the NASA media guidelines.
- **Open source and third-party assets:** three.js (MIT), Draco decoder (Apache-2.0, `public/draco/LICENSE`), Poly Haven textures (CC0 1.0, `public/textures/polyhaven/LICENSES.json`), Inter font (SIL OFL 1.1, Google Fonts), Leaflet (BSD-2-Clause, planning display).

This is a hackathon demo, not a NASA product. No endorsement by NASA, JPL, Caltech or USGS is implied. Per-asset sources, terms and open items are in [Data sources and asset terms](REFERENCES.md).
