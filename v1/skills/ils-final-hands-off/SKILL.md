---
name: ils-final-hands-off
description: Keep a Zibo 737 ILS/autoland stable after LOC and G/S capture. Use when flying an ILS, APP mode, dual autopilot autoland, short final, or recovering from an unexpected climb on approach.
---

# ILS final — hands off the modes

After **VOR/LOC** and **G/S** are captured with CMD engaged, the autopilot is flying the approach. Most button presses on final make it worse. Hands off means leave the working controls alone, not stop calling the instruments. These mode-preservation rules do not authorise continuing a failed autoland: use the early manual-handoff procedure in `landing` only for a deliberately planned manual approach; otherwise follow `go-around`.

Tools: autopilot buttons are the `cockpit_mcp_and_autopilot` tool (`action` values below); readings are `read_reading` / `read_group` on the `flightsim-pilot` server. The client may prefix tool names with the server name.

## Identify the state before acting

Read active `fma-pitch` separately from `fma-pitch-armed`, then cross-check deviation, charted geometry and actual descent over successive reads:

| What you read | What to do |
|---|---|
| `ALT HOLD` active, `G/S` armed, below the beam outside capture distance | Capture is still pending. Hold the permitted intercept altitude on the existing CMD, configure and keep scanning; do not set missed-approach altitude or engage the second CMD yet. |
| `G/S` active, deviation near centre, sustained descent along the charted path | Capture is verified. Perform the allowed final actions below, one at a time with a fresh read after each. |
| Unknown mode code or indications that disagree with geometry/flight trend | Do not decode it as capture. Keep verified safe guidance while checking; if capture/guidance cannot be confirmed with adequate margin, follow `go-around`. |
| Previously verified G/S capture is lost, or the coupled approach becomes unstable | Follow `go-around`; do not troubleshoot by alternating MCP altitudes or selecting LVL CHG/V/S to force a descent. |

A populated armed field, valid receiver flag, centred localizer or two CMD lights does not establish vertical capture. A full-scale below-path deviation is not glideslope alive or capture, and a descent in `MCP SPD` is not G/S tracking. Until the capture row is satisfied, use the intercept procedure in `descent-and-approach`, not the captured-final actions.

## Hard rules on final

Once **VOR/LOC** is active and **G/S** is armed or active:

| Do | Do not |
|---|---|
| Configure gear / flaps / speedbrake / CONT per checklist | Press `cmd-a`, `cmd-b` or a hold variant again |
| Set landing speed once (`set-speed`); leave it | Toggle `app`, `vor-loc`, `lvl-chg`, `vnav`, or `hdg-sel` |
| After verified G/S capture, engage **`cmd-b-hold` once** early (before 1500 ft height AGL), confirm both CMD lights, then stop pressing CMD and keep scanning | Engage the second CMD while G/S is only armed, or “re-engage” dual AP mid-final |
| After **stable G/S capture and established descent**, set MCP missed approach (`set-altitude`) | Set missed MCP if G/S is not confirmed captured |
| Monitor only: IAS, VS, height AGL, altitude, FMA, both CMD lights, localizer and glideslope dots | Fix a broken G/S with V/S scrapes close-in |

## Dual AP (autoland)

1. Capture LOC/G/S on **CMD A** alone first.
2. When established and still above ~1500 ft height AGL, use **`cmd-b-hold` once** (press and hold). A short `cmd-b` press only changes over from CMD A to CMD B.
3. Read `mcp-and-autopilot.cmd-a` and `mcp-and-autopilot.cmd-b`. Both must be on (also visible in `get_function_states`).
4. If the hold engages the requested CMD but drops the other, dual engagement failed despite `verified: true`. **Go around immediately**; do not try the opposite hold or continue to the flare on one channel.
5. If both remain on, **never press either CMD button again** unless the published go-around requires it. If one later goes out on final, **go around**, not a late manual salvage.

## Unexpected climb on approach

If vertical speed goes positive after you were descending on G/S:

1. Read `mcp-and-autopilot.selected-altitude` and the FMA readings (`fma-pitch`, `fma-pitch-armed`, `fma-roll`) immediately.
2. Check the active pitch mode and CMD lights before attributing the climb to the selected altitude: `ALT HOLD` holds the current altitude, whereas LVL CHG/V/S can fly toward an MCP target. An MCP value above you does not by itself explain the response or restore G/S.
3. **Do not** alternate higher/lower MCP settings to test the guidance, or force a late descent onto the path inside ~3–4 NM when high.
4. Fly the **published missed approach** (`to-ga-left`, flaps/gear schedule, MCP missed altitude), then set up a clean second ILS.

## Allowed final actions only

- Checklist config: `gear` value 2, flaps to schedule (`cockpit_brakes_flaps_and_gear` `flaps`), `cockpit_engine_start` `engine-1-start` and `engine-2-start` with value 2 (CONT), `speedbrake` value 1
- One speed set (`set-speed`) to target approach speed
- One MCP missed-approach set (`set-altitude`) **after** G/S is clearly captured and VS is a steady descent
- One `cmd-b-hold` for dual channel, then hands off CMD buttons while continuing instrument reads
- Early planned manual handoff: the verified sequence in `landing`, completed before the 1,000 ft AGL stability gate; no elevator inputs against engaged CMD
- Go-around: `to-ga-left` (in `cockpit_engines_and_thrust`) when unstable, G/S lost or dual-channel engagement fails

## Verify after every allowed action

Read back before touching anything else:

- `fma-pitch`, `fma-pitch-armed`, `fma-roll` (text modes, e.g. `G/S`, `VOR/LOC`)
- `cmd-a` and `cmd-b` (lights; also `get_function_states`)
- `flight-instruments.vertical-speed` (must stay negative on G/S)
- `flight-instruments.airspeed`
- `flight-instruments.height-agl` and `altitude`

Distance and deviation come from `radios-and-ils`: `nav-1-dme` (nm), `nav-1-localizer` and `nav-1-glideslope` (dots), `nav-1-glideslope-flag`, and `nav-1-ident` (must match the chart). Cross-check with `latitude` / `longitude` and `ground-speed`.

If pitch FMA and the lights disagree, or APP/G/S indications disappear while still supposed to be on the slope — **go around**, do not experiment.

## Continue the monitoring loop

If the approach remains safe and no control change is needed, the next action is another `read_flight_deck_indications`, not a closing reply promising a later check. Continue through the 1,500 ft autoland checks, the 1,000 ft stability gate, minima, FLARE and touchdown in `landing`; read often enough not to pass the next gate unseen. After confirmed touchdown, follow its stopping sequence and `after_landing` verification. Dual CMD engagement or a completed landing-configuration checklist is not the land-and-stop endpoint.
