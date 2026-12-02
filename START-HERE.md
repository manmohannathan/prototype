# Labuan Legends AR — UMSKAL complete content edition

This edition extends the room exploration to all 13 floors and all 31 entries in the supplied directory. It retains the current page theme; the next visual-polish stage is separate.

## Open the project

1. Extract Labuan-Ar-UMSKAL-Complete.zip into XAMPP's htdocs.
2. Start Apache and open http://localhost/Labuan-Ar-UMSKAL-Complete/ on your computer.
3. Choose UMSKAL in the 3D preview, then tap the tower or choose a floor in More.
4. Drag a gold prop to see the concept change. Tap a room name to open its animated explanation.
5. Swipe vertically across the floor tray to change floors. Drag the tray to adjust its extraction; pinch to zoom.
6. Choose Reassemble to return to the campus model.

Phone camera access requires HTTPS, such as the existing GitHub Pages deployment. Publish the extracted project contents, including index.html, coding, libs and assets, not the ZIP itself.

## What is complete in this edition

- Floors 1–13, with every facility name copied from the supplied sign. No Floor B.
- 31 room activities using seven interaction types: connect, ordered process, route, match, compose, adjustment and telescope aiming.
- Character conversations with speech bubbles, mouth movement, blinking, nodding and gesturing. Dialogue changes with the activity outcome.
- Shared room state: changes to a 3D prop are reflected in the corresponding gallery, and gallery changes return to the model.
- Interactive light/shadow, responsive-screen, network and telescope illustrations; fictional planning and discussion activities for the other facilities.
- Per-room reset, movement pause, keyboard alternatives and reduced-motion support.
- AR detail trays remain over the marker. The calibrated AR camera is unchanged. Reassemble restores the original campus model.

The new gallery scenes run live in the browser and respond to input; they are not prerecorded MP4 clips. The old UMSKAL MP4 files are retained as legacy assets but are no longer the UMSKAL gallery content. Other landmarks retain their existing galleries and films.

## Content accuracy and language

The photograph supplies facility names only. Interiors, props, conversations and learning situations are explicitly illustrative. They do not describe surveyed layouts, real equipment, university procedures, teaching curricula or real indoor routes. Anggerik Room is presented as a directory-finding example because its purpose was not provided.

The English names retain the sign's spellings, including Advance Research Lab, Cafetaria and Official Ruqyah Hilal Observatory. This edition's new activity explanations and character dialogue are English. The surrounding interface and basic playback controls retain the English/Malay option; the Malay notice identifies the English illustrative content.

Room states persist while the page is open and reset on reload. Reset this room clears that room only. The existing floor journal records opened floors, not completion of every room activity.

## Editing guide

- coding/content/landmarks/umskal.js — exact directory names and floor descriptions.
- coding/content/umskal-studies.js — all 31 activity scripts, dialogue and outcomes, grouped by floor.
- coding/features/umskal-room-study.js — live SVG room artwork, character movement and gallery gestures.
- coding/features/umskal-model-rooms.js — schematic 3D room zones and movable props.
- coding/features/umskal-study-state.js — shared 3D/gallery state.
- coding/features/floor-discovery.js — room gallery integration.
- coding/features/scene.js — taps, dragging, zoom and floor framing.
- coding/features/interaction-effects.js — extraction, marker-centred AR tray and reassembly.
- coding/styles/content-study.css — content layout and readable controls.

The original models, target pictures and compiled marker files are preserved. AI, Compare and Then & Now remain absent. Optional YouTube videos and the supplied UMSKAL narration remain available.

See VALIDATION.md for the checks performed. Test the deployed site on the presentation phone with the printed marker and room lighting before the demonstration.
