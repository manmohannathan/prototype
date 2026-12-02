# Validation — UMSKAL complete content edition

## Browser checks performed

- All 13 exact directory entries, containing 31 facility names; excluded lower level absent.
- Every facility opens its own script, conversation and activity.
- All seven interaction types reach their stated outcome using keyboard input.
- Real pointer input for connector connection/disconnection, sequential card movement, rejected skipped stages, rejected incorrect match, valid matches, composition, light adjustment and telescope aiming.
- Actual touch events move a visitor between stops. Pointer cancellation restores a live adjustment.
- A real pointer drag on a Floor 9 model prop changes the corresponding gallery state without opening a popup.
- Character poses change while playing and freeze when paused. Reduced-motion preference starts the movement paused.
- Galleries fit 320, 390 and 844 pixel viewports; full facility names remain available.
- Reassemble and session exit clean up the active experience.
- All 31 props on all 13 selected floors project inside the synthetic AR camera view; AR reassembly restores the campus.
- Real MindAR processing of synthetic video containing the four supplied target images: detection, room gallery, target switching, loss and camera-track cleanup.

## Source and package checks

JavaScript syntax, local imports, exact floor numbering, original model/marker/target asset hashes and ZIP integrity are checked before packaging.

## Limits

The camera tests use synthetic marker video, not a physical Android or iPhone camera. They do not establish tracking smoothness, lighting tolerance, battery use or sustained performance on the presentation phone. No on-site interior survey or verification of university procedures was performed. Gallery activity dialogue is English; the outer interface retains its existing language options.

Final source/package checks passed: 33 JavaScript files, all relative imports, 13 floor numbers, 31 names, 17 preserved model/marker/target assets, unchanged other-landmark content and ZIP CRC integrity.
