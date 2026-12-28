# RAJOTTO (রাজত্ব)

A browser-based open-world Bangladesh game built with Three.js.

## Play

Open the deployed site in a modern desktop or mobile browser. An internet connection is required to load Three.js and the Bengali web fonts from their CDNs.

## v45 update

- Four-shot 3D cinematic intro with letterboxing, Bengali captions, generated music, skip/start controls, and RAJOTTO / রাজত্ব branding.
- Twenty-story-mission campaign, **কালো জাল**, with dialogue, travel, melee, shooting, waves, bosses, search, survival, allies, chase, and race objectives.
- Story progress is saved locally. The story menu is available from the **গল্প** button; **Z** fires during a shooting objective and **Enter** advances dialogue.
- Existing open-world gameplay, vehicles, NPCs, interiors, weather, audio, inventory, GPS, and dynamic jobs remain in the same entry point.

## Controls

- Desktop: WASD/arrow keys to move, Shift to run, mouse to look, E to interact, X/click to punch, F to enter/exit a vehicle, Q to talk/buy/use, P for phone, J for jobs, I for inventory, Z for story shooting, N/B/M for maps, G for graphics, K for music, R for weather, and T for time.
- Mobile: on-screen directional/action buttons, including **গল্প** and **গুলি**; drag on the game view to rotate the camera. Phone/settings provide additional controls on small screens.
- Esc skips the cinematic intro. Enter/Space can start or finish it when its start button is available.

## Save data

RAJOTTO uses `rajotto.save`, `rajotto-world-v1`, and `rajotto-story`. Existing `dhakaRider.save`, `dhaka-world-v1`, and `dhaka-story` values are read as a fallback and retained for backward compatibility. The existing confirmed **নতুন খেলা** action removes world/player save data only; story progress is not automatically deleted.

## Deployment

Cloudflare Pages static hosting; the game entry point is `index.html`.
