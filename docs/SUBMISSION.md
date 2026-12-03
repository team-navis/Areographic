# Areographic project text archive

This page preserves the English project text written by team navis for Areographic, as saved on 15 November 2026. It has not been verified against the accepted final submission, so read it as an archive copy and not as the official record. The original text follows unchanged, and the two pre-submission review captures are linked instead of embedded.

## Summary

Areographic is a browser-based prototype of a Marswalk planning and field-support system. It brings NASA terrain data and Perseverance observations into two complementary views: a map-based planning display and a helmet-style, first-person exploration interface. In the field view, users compare a planning image with terrain, record six types of visual observations, collect simulated samples, and make explicit return decisions. Published mineral maps provide scientific context without turning uncertain biosignatures into a claim of life. The project addresses the Martian Map challenge through a workflow focused on what a crew member needs to see, decide, and record. Its intended impact is clearer preparation and more traceable field observations for future surface exploration. Mission telemetry, alerts, and crew movement are simulated.

## Details

Scientific maps and images contain information that matters to surface exploration, but a crew member also needs to know what to look at, what decision is theirs to make, and what to record at each stop. Areographic explores how these needs can be supported through a planning display and a first-person field interface.

The planning display presents regional map layers and candidate exploration areas. The field interface presents the exploration sequence from the astronaut's point of view: compare a planning image with the terrain, record observations, collect a simulated sample, document the site, and choose when to return.

Observations cover layering, grains, sorting, veins, spots, and possible non-biological explanations. The interface records the user's answers instead of automatically interpreting them as evidence of life. The planning display receives field records and a completed Marswalk report from the helmet interface.

NASA information shapes the experience. HiRISE and CTX terrain products provide spatial context. Perseverance traverse and camera products inform the route and local terrain presentation.

The WATSON image PIA26368 and published PIXL mineral map PIA26640 support the reference material shown during observation. Archived observations, published analysis, estimated positions, and simulated mission values are distinct categories; the prototype does not perform a new PIXL analysis or detect life.

The creative contribution is the presentation of scientific context at two scales: a map for preparation and a compact sequence of actions in a helmet-style view. The field interaction keeps the human observer responsible for comparison, uncertainty, and return decisions. Alert acknowledgment, choosing to return, and starting the return are separate actions, with their state transitions recorded.

The prototype runs in a web browser using JavaScript, HTML, CSS, Three.js/WebGL, Leaflet, and Vite, with a public GitHub Pages deployment.

The habitat, crewed rover, and Areographic spacesuit are fictional demonstration elements. The default spacesuit was reconstructed from a team-approved generated reference using TRELLIS.2 and refined with Blender/Python. NASA's Mark III model is retained for comparison and as a loading fallback, not as a validated Mars spacesuit.

Oxygen, radiation dose, crew movement, communications, and environmental alerts are simulated and are not validated operational models. The intended benefit is a clearer way to communicate and explore how NASA resources could support human surface work; real mission use would require validated models, hardware integration, and evaluation with domain experts.

## Pre-submission review captures

- [Areographic landing screen, pre-submission review capture.](submission-review/latest-landing.png)
- [Areographic helmet display, pre-submission review capture.](submission-review/latest-hud-disclosures.png)
