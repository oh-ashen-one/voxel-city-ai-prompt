Build a voxel city that builds itself, as ONE self-contained file named game.html, using three.js (load it from https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js, no other libraries, no external images, models or fonts). Do not ask questions.

It will be recorded as a 12 second video in a wide strip of 1080x360 pixels, placed next to the same city built by other AI models. Make yours the one people pick.

THE CITY
- A voxel island or valley seen from above: terrain, water, trees. At 0 s it is almost empty land with the first construction already happening.
- Over the video it grows into a full city: roads are laid first and buildings rise along them piece by piece, from small houses to tall towers. Construction must be clearly visible (blocks dropping into place, cranes, dust), not objects just popping in.
- At least 5 building types, plus parks and one bridge. Cars drive on the finished roads and stay on them, people walk, boats move on the water.
- Day turns into evening: during the low flight at the end windows and street lights glow.
- A big landmark tower is finished near the end.
- A small HUD in the top left corner: YEAR, PEOPLE, BUILDINGS, CARS. The numbers follow what happens on screen.

TIMING AND CAMERA
- 0 to 7 s: the whole land is in frame, the camera orbits slowly. Building is already going on at 0 s.
- 7 to 9 s: the camera swoops down towards the main street.
- 9 to 12 s: low flight along the street through the evening city, ending at the landmark tower.

TECHNICAL RULES
- The page fills the window. Draw only the city and the HUD: no titles, buttons or captions.
- Keep the top right corner (460x80 px) and the bottom left corner (420x120 px) free of the HUD, labels will be placed there.
- Expose window.setTime(t), t in seconds from 0 to 12. It sets the whole scene (construction, traffic, camera, particles, light, HUD) for that moment. The same t must always give the same picture: simulate with a fixed time step and a seeded random generator, with no dependence on real time. It must work when called with increasing t in steps of 1/30.
- When setTime is not being called, play automatically and loop.

CHECK YOUR WORK
Run `python shot.py 0 3 6 8 10 11.9` in this folder. It renders game.html at those moments into shots/ and prints console errors. Look at the pictures with the Read tool, fix what is broken, ugly, hard to see or empty, and check again. Stop when you are satisfied.

Everything not written above is your decision: art style details, colours, sky, lighting, effects, animation, extra life in the city. Make it as detailed, colourful and polished as you can.

Your city will look different from mine. Each run gives a new result.
