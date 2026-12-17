---
name: go-around
description: Go around from an ILS or other approach in the Zibo 737-800X. Use when approach guidance fails, the approach is unstable by 1000 ft AGL, the required visual references are missing at the minima, or autoland does not arm or flare.
---

# Go-around

Decide early. If guidance fails, the approach becomes unstable, or the visual references are absent at the applicable minima, go around. Never continue descending simply because a command was accepted: establish confirmed guidance or take control.

1. Push `to-ga-left` once in `cockpit_engines_and_thrust`. Verify increasing thrust, the FMA (`fma-pitch`, `fma-roll`, `fma-autothrottle`) and both CMD lights. TO/GA or flight-director bars alone do not mean the autopilot is flying.
2. Select flaps 15 and retract the speedbrakes. If both CMD lights are off or guidance is not controlling the flight path, immediately use the manual-control handover in `fly-the-airplane`: verify override on and actual `pitch-input` response. At normal approach speed, smoothly establish about 15° nose up initially, then follow valid flight-director guidance and adjust for airspeed and a positive climb; do not wait for mode troubleshooting while still descending.
3. Follow the published missed approach lateral path, altitude and speed schedule. Brief these before final from the chart or route skill. Do not substitute a turn back toward another approach or an arbitrary heading/altitude while recovery is unresolved.
4. Verify a positive rate before retracting the gear. Set and read back the published missed approach altitude; accelerate and retract flaps on the scheduled speeds. Continue checking attitude, airspeed, thrust and terrain clearance.
5. At the procedure’s mode-change point, select the required lateral/pitch mode once and read the active FMA and selected values. LVL CHG annunciates `MCP SPD` in pitch. A blank pitch FMA, lit button alone, or a V/S read-back different from the request is not verified guidance: do not repeat LVL CHG, V/S or ALT HOLD presses. Maintain verified manual control; re-engage CMD only with confirmed modes and verify the actual flight path. Report unresolved feedback faults once the airplane is safe.
6. The flight phase returns to `climb`. Establish a controlled climb and level at the safe missed-approach altitude before planning another intercept. Use `assess-flight-state`, then `descent-and-approach` only after control authority and required guidance are available; otherwise tell the user why you cannot continue safely.

Issue each mode action once, observe its effect, and decide the next action from the resulting airplane state.
