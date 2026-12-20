# ULTRA: RACING — first playable foundation

This is the first runnable browser build, not the finished AAA game. It loads the supplied GMC motorhome and supplied garage GLB, provides a grassy practice environment, a selectable lobby for Circuit Racing / Stunt Challenges / Off-Roading, a garage entry, keyboard driving and touch driving buttons, and chase/cockpit camera switching.

## Run it

GLB files must be served over HTTP (not opened directly as `file://`). From this folder run:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in a modern browser. On a phone, the computer and phone must be on the same Wi-Fi; open `http://YOUR-COMPUTER-LAN-IP:8000`.

Three.js is loaded from jsDelivr, so an internet connection is required. The supplied 3D assets are in `assets/`.

## Controls

- Desktop: W/↑ accelerate, S/↓ brake/reverse, A/← and D/→ steer.
- Touch: left/right, brake, throttle buttons.
- Camera button toggles chase and cockpit-style views.
- Exit returns to the lobby.

## Important current limitations

This first build is a local practice foundation. It does not yet implement real circuit checkpoint/lap logic, stunt scoring, off-road missions, full vehicle physics, multiplayer networking, authentication, cloud saves, redeem-code validation, owner gifting, or the complete map-streaming system. Those require additional implementation and secure server infrastructure. The grass GLB and other supplied vehicle models are retained for the next asset integration pass; the current scene uses lightweight grass instances to keep initial loading manageable.

The garage and GMC models are loaded from the exact uploaded GLB files. The uploaded garage model's CC-BY-4.0 attribution should be included in the eventual credits screen.

## Background environment update
The countryside background now uses the supplied `grass.glb`, `tropical_plants_pack_m02p.glb`, `crystal_stone_rock.glb`, and `cobblestone_ground_-_lowpoly.glb` assets. It adds instanced grass scatter, distant rolling hills and mountain silhouettes, tree clusters, rock/plant landmarks, and a cobblestone approach near the garage. The environment is decorative and does not yet implement final terrain collision, streaming chunks, or the completed circuit/stunt/off-road map layouts.
