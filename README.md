# Neon Palms: Courier Run

An original open-city browser driving game built for the **Ultimate AI Game Hackathon** by Starfield Labs. You are a courier in the fictional coastal city of Neon Palms. Complete 5 deliveries against the clock.

**Play:** https://papabear-pixel.github.io/neon-palms-courier-run/

## How to run
Open the play link above, or open `index.html` in any modern browser. No install, build step, account or API key is needed.

## Controls
- WASD / arrow keys: drive
- Shift: boost, Space: brake
- E: talk to a nearby pedestrian
- P: pause, R: reset car, M: mute
- On-screen buttons on touch devices

## AI in the game
- **Adaptive AI dispatcher:** chooses pickup and drop-off routes based on your courier rating, generates the client, cargo, pay and time limit, and eases the route after an expired order.
- **Traffic AI:** 26 cars drive lane-based routes around the city and affect your rating when you collide with them.
- **Pedestrian NPCs:** 42 pedestrians wander the city with their own destinations and dialogue lines.
- All of this runs locally in the browser with lightweight procedural AI systems. No paid API is called during play, so judging is free.

## How AI was used to build it
An AI coding assistant (Muse, by Meta) helped design the game concept, write the single-file HTML/CSS/JavaScript implementation, and draft this README and the submission text. All art is drawn procedurally with Canvas code; no assets, characters, maps, music or code from GTA or any other game are used. Inspired by means only the ambition of an open city you can drive around.

## Tech
Vanilla JavaScript, HTML5 Canvas, Web Audio API, GitHub Pages.
