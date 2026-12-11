---
name: go-around
description: Go around from an ILS or other approach in the Zibo 737-800X. Use when approach guidance fails, the approach is unstable by 1000 ft AGL, the required visual references are missing at the minima, or autoland does not arm or flare.
---

# Go-around

Decide early. If guidance fails, the approach becomes unstable, or the visual references are absent at the applicable minima, go around. Never continue descending simply because a command was accepted: establish confirmed guidance or take control.

1. Immediately select `to-ga-left` in `cockpit_engines_and_thrust`; do not first diagnose APP or V/S. Verify rising thrust and the FMA (`fma-pitch`, `fma-roll`, `fma-autothrottle`). If thrust does not rise, take manual thrust control (read A/T state before any toggle) and use `throttle` to set the published go-around thrust; verify N1 and climb performance. A higher MCP speed alone does not provide go-around thrust.
2. Follow the TO/GA flight-director pitch guidance. If it is unavailable, use about 15° nose up initially, adjusting for airspeed and terrain clearance. If the autopilot disconnects or commands an unsafe path, take control immediately: confirm joystick override, use small `pitch-control` corrections, and read pitch, its trend, IAS and vertical speed after each. Arresting the sink is not yet a safe climb; do not leave a fixed elevator input while programming the MCP.
3. Retract any deployed speedbrake (`speedbrake` value 0) and select the published go-around flap setting (normally flaps 15 from landing flaps). Verify configuration; do not retract further while still sinking. Keep gear down until a positive climb is confirmed, then retract it and follow the scheduled flap retraction speeds.
4. Follow the prebriefed published missed-approach track and set its altitude on the MCP. Obtain these before final from the chart (`list_documents` with kind `chart`) or the route skill; do not invent them. If a chart must be consulted again, first establish a safe climb rather than reading it during a low-altitude descent.
5. The flight phase returns to `climb`. Read the situation again with `assess-flight-state`, then fly another approach with `descent-and-approach` or tell the user you cannot continue safely.

Issue each mode action once, observe its effect, and decide the next action from the resulting airplane state.
