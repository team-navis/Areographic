# Development history

## Repository notes

This public repository is a snapshot started from the current product files. It does not include the Git history or old test captures of the original private repository, which is kept as is. Branch names, commit IDs and verification records in older development documents describe that time, not this repository's history. Event rules, team decisions and data-source research are kept in the separate [hackathon-kit event workspace](https://github.com/team-navis/hackathon-kit/tree/main/workspace/2026-nasa-space-apps-seoul). Each team member uses their own AI and development setup. Personal accounts, credentials and secrets are not stored in the repository. The [GitHub Pages demo](https://team-navis.github.io/Areographic/) is deployed manually from Actions, not on every push. Deployment and official submission are separate steps.

More documents: habitat control room [docs/immersive-control.md](immersive-control.md), field HUD and route [docs/stage2-hud-route.md](stage2-hud-route.md) and [docs/hud-design-basis.md](hud-design-basis.md), astronaut and rover controls [docs/stage1-demo.md](stage1-demo.md), data sources and limits [docs/stage1-data-assets.md](stage1-data-assets.md).

## Earlier integration state

These notes describe the integration branch before the afternoon of 2026-11-15. Some details changed later: the habitat now has one large screen that opens the planning display instead of three monitors, and the EVOVA models were removed.

- A browser demo built on the 3D astronaut and rover of `demo/3d-stage1`. NAVIS / HABITAT ALPHA was a label on the demo screen. The final product name was not decided at that time.
- Start, habitat control, indoor walking and the surface excursion use one real 3D world. Warm metal panels, a workbench, three monitors, a Mars window and an airlock are procedural models. From the astronaut's view you can walk inside the habitat with `WASD`.
- Walls and ceiling are stepped metal panels with fasteners. Furniture has a folding workbench, recessed doors, hinges, drawers and latches on carrying cases. Surfaces use painted and brushed metal. The airlock door has a real see-through window. Static diffuse indirect light accounts for position and occlusion.
- The three monitors showed terrain and observation data, route and mission plan, and astronaut and rover status. Clicking a monitor moved the camera in and let you use the detail tabs on screen.
- Indoors, walls, desks, chairs and other furniture have collision. You look around with mouse drag or arrow keys. Opening and closing a monitor returns you to the spot where you stood. Passing the airlock leads to the helmet HUD, the fixed-route Marswalk and rover board and get off.
- Habitat and field share the mission state in the same browser. While walking indoors, EVA distance, time and oxygen do not advance. The selected plan and the indoor position are kept.
- The field HUD is the evidence-based HUD of `demo/hud-route` (green normal display, yellow and red alerts, fixed status band at the top, minimap, arrive → task → record → return → End Marswalk). The HUD has no mouse targets. It uses hand-controller keys (`1`, `2`, wheel, `M`) and voice `V`. The **spacesuit and mission status** content of `feat/immersive-mission-control` (calculation conditions, unconnected sensor items, stopped speed 0, calculated remaining travel time) is in a display-only layer opened and closed with button 2 or the voice word "detail".
- Terrain uses archived HiRISE/CTX observations. Habitat, people, rover, movement and oxygen are virtual or simulated, not live sensors.
- Implementation: one Three.js 3D scene, CanvasTexture summaries on physical monitor meshes, DOM detail overlays after the camera arrives, Vite. This replaced the earlier 2.5D image scene and the CSS3D render path. The earlier habitat concept image was kept as a reference asset and was not used in the running screen.
- The branch `integrate/immersive` was a local integration candidate that merged `feat/immersive-mission-control` (`04ed300`) into `demo/hud-route` (`80e0e10`). Inside the habitat it followed the former, outside the latter. Choices and checks: [integration-immersive.md](integration-immersive.md). It was not yet reviewed by the team and not pushed.
- The surface excursion is fixed-route movement along the real Perseverance traverse (M20 traverse). It runs Confirm arrival → task (H2) → record (H3) → return (H5) → arrive at habitat → End Marswalk. The NASA Mark III spacesuit is a static model with no rigging, walk cycle or seated pose.

Quick demo at that time:

1. Choose **Habitat Planner**, click one of the three monitors or press `1`, `2`, `3` to open the detail screen. `Esc` returns to the planner seat.
2. In the centre **Route and mission plan → Start plan**, compare terrain layers and candidate sites. On the left, **Science and observation data** shows the elevation profile, waypoints and sources.
3. Choose **Astronaut view · walk the habitat** or **Surface Astronaut** on the start screen. Walk indoors with `WASD` and look around with mouse drag or arrow keys. Face a monitor and press `F` or click it to open the detail screen. `Esc` returns you to where you stood.
4. Walk through the airlock on the left to switch to the field HUD. Outside, hold `W` to move forward on the fixed route (free `WASD` walking ends here). Stop within 3 m of the rover on the route, press `E` to board, `Shift`+`W` to drive faster, stop and press `E` to get off. In the HUD, `2` opens the spacesuit and mission status layer and `1` runs the highlighted item.
5. In **Switch role → Habitat Planner → Astronaut and habitat operations**, check the same mission position, oxygen and rover state. Switching back to an astronaut who already left continues the Marswalk.

At that time the work passed **31** `npm test` tests and a production build. The indoor model and indirect light changes were checked on a 1512×1243 desktop screen: walking, desk collision, monitor click and `F` entry, rover detail tab, `Esc` return, airlock passage and the link to the field HUD. Earlier HUD and rover board checks and these checks are recorded separately in the [control room document](immersive-control.md). Mobile controls and low-end GPU performance were not verified. Earlier `capture:stage1` and `capture:rover` results are not used as verification of these changes.
