---
name: go-around
description: Go around from an ILS or other approach in the Zibo 737-800X. Use when approach guidance fails, the approach is unstable by 1000 ft AGL, the required visual references are missing at the minima, or autoland does not arm or flare.
---

# Go-around

Decide early. If guidance fails, the approach becomes unstable, or the visual references are absent at the applicable minima, go around. Never continue descending simply because a command was accepted: establish confirmed guidance or take control.

1. Commit to the missed approach, then use `to-ga-left` in `cockpit_engines_and_thrust`. Verify rising thrust, the FMA (`fma-pitch`, `fma-roll`, `fma-autothrottle`) and CMD lights; command acceptance alone does not prove an automatic go-around.
2. If the autopilot disconnects or guidance fails, establish manual control immediately: verify joystick override on, control bank toward wings level, follow valid go-around pitch guidance and monitor airspeed and pitch trend. Retract deployed speedbrakes and verify them stowed. Keep scanning after every small input; do not resume descent or diagnose modes while the flight path is unstable.
3. Follow the published missed approach: lateral path, altitude and configuration schedule. The chart is a `flightsim-pilot` document (`list_documents` with kind `chart`); do not invent the altitude. A route skill may list it.
4. Retract the gear after a positive rate of climb and the flaps on the scheduled speeds. Set the missed approach altitude on the MCP.
5. Establish the safe missed-approach track and altitude before attempting another ILS. If using automation, complete the verified handover in `fly-the-airplane`; a heading selection with CMD off is not guidance being flown. Then reassess with `assess-flight-state` and `descent-and-approach`, or report why another approach is unsafe without abandoning a still-controllable airplane.

Issue each mode action once, observe its effect, and decide the next action from the resulting airplane state.
