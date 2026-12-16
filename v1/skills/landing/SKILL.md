---
name: landing
description: Land the Zibo 737-800X with a proper dual-autopilot ILS autoland. Use when setting up before intercepting the ILS, capturing LOC and G/S, engaging the second autopilot, checking that autoland is really armed, flying flare and rollout, completing after-landing cleanup, or deciding between autoland, a single-autopilot ILS and a go-around.
---

# Landing — ILS autoland

Tools: autopilot buttons are `cockpit_mcp_and_autopilot`, radios are `cockpit_radios_and_ils`, gear/flaps/autobrake/speedbrake are `cockpit_brakes_flaps_and_gear`, go-around is `to-ga-left` in `cockpit_engines_and_thrust`. Readings come from `read_reading` / `read_group`. The client may prefix tool names with the server name. What not to press once on final is in `ils-final-hands-off`; this skill is the setup and the sequence. The flight phase is tracked automatically; do not set it.

Read `read_checklist` category `landing` before intercept and keep its separate sections available. Mark each action or indication when confirmed, not as a batch after stopping. A lever selection and its annunciator are separate checks; discover the required reading if the combined flight-deck scan does not include it.

## Autoland is not an ILS with one autopilot

A coupled ILS with a single autopilot (CMD A only) tracks LOC and G/S down to minima but does not flare or roll out. You land it manually, so tell the user that the landing needs manual input. Do not call it an autoland. A proper autoland needs both autopilots engaged and the autoland armed (checks below).

## Before intercepting the ILS

Set up and read back each item:

1. **Nav 1 and Nav 2** on the same ILS frequency: `set-nav-1-standby-frequency` / `set-nav-2-standby-frequency`, then `nav-1-swap` / `nav-2-swap`. Frequency, identifier and course come from the chart (`list_documents` / `read_document`), never from memory. Verify `radios-and-ils.nav-1-ident` and `nav-2-ident` match the chart.
2. **Course 1 and Course 2** on the published inbound ILS course: `set-nav-1-course` and `set-nav-2-course`; read `nav-1-course` and `nav-2-course`.
3. **MCP altitude and pitch mode**: retain the chart-supported intercept altitude with active `ALT HOLD` while G/S is only armed. Being below the slope calls for level flight until capture, not a lower MCP target. Set the missed-approach altitude only after active `fma-pitch` `G/S` and established descent; see `descent-and-approach` and `ils-final-hands-off`.
4. **A/T ARM** on and **flight directors** on. `a-t-arm-toggle` and `flight-director-toggle` flip each press: read `get_function_states` first.
5. **Configure while level before capture**: reduce speed in steps and extend flaps within the documented limits, checking actual IAS and flap position each time. Complete Approach REF as in `descent-and-approach`; select its weight/flap-dependent VREF plus the documented correction once suitably configured, and read back the new selected speed and actual IAS. An intercept speed of 160–180 kt is not a landing target. Do not leave the intercept speed selected after extending landing flaps.

You may still be flying LNAV/VNAV, HDG SEL or LVL CHG. The ILS takes over when you arm and capture APP.

## Intercept and capture

1. Get onto an intercept heading, preferably 30° or less from the localizer course.
2. Press **`app`** once. Read the FMA: `fma-roll-armed` `VOR/LOC` and `fma-pitch-armed` `G/S`. Do not press CMD B yet.
3. **Localizer captures**: `fma-roll` becomes `VOR/LOC` and the airplane turns onto the centreline; G/S stays armed. Complete the G/S-alive checklist while waiting for capture: gear down and three green separately verified, flaps through 15 within limits toward the landing setting, both engine start switches CONT (`cockpit_engine_start`, `engine-1-start` and `engine-2-start`, value 2), speedbrake lever armed and SPEEDBRAKE ARMED indication separately confirmed. Do not retract an already-correct landing configuration to recreate a missed intermediate check.
4. **Glideslope captures**, normally from below: `fma-pitch` becomes `G/S` and the descent begins. You now have a coupled ILS, but not yet an autoland.

Do not intercept the glideslope from above and do not press APP repeatedly; if the capture does not happen, go around rather than experiment.

## Second autopilot

With CMD A flying the coupled approach and APP armed, use **`cmd-b-hold` once** (press and hold; if B is flying, use `cmd-a-hold` instead). A short `cmd-b` press only changes over from A to B and never gives two channels. Both must be engaged **before 800 ft radio altitude**; below that the second autopilot is locked out. In practice do it right after G/S capture and well above 1,500 ft. Read `cmd-a` and `cmd-b` (both on). Never press either again (see `ils-final-hands-off`).

## Checks at about 1,500 ft radio altitude

Read `flight-instruments.height-agl` and the group `mcp-and-autopilot`. This is the autoland verification point; the second autopilot's pitch channel becomes active and the dual-channel checks run:

- `fma-roll` `VOR/LOC` and `fma-pitch` `G/S` (captured).
- `fma-pitch-armed` **`FLARE`** and `fma-roll-armed` **`ROLLOUT`**.
- `cmd-a` and `cmd-b` both on.

On the real PFD **SINGLE CH** disappears and **LAND 3** (or FLARE armed) appears. The MCP server has **no reading for that annunciation**, so you cannot see it: rely on the FMA readings and the CMD lights. Do not continue expecting an autoland if FLARE is not armed or one CMD is off. **FLARE must be armed by 350 ft radio altitude**; if it is not, treat it as an autoland failure and go around.

## Stabilised by 1,000 ft

Complete and verify the following by about 1,000 ft above the runway, not between 1,000 and 500 ft. Check QNH altitude against threshold elevation as well as terrain height; low terrain clearance earlier requires immediate attention. If configuration, speed or guidance is not stable at the gate, go around. Once captured, leave `VOR/LOC` + `G/S` active: no `lnav`, `vnav`, `hdg-sel`, `v-s` or `lvl-chg`.

- Gear down (`gear` with value 2), all three gear-down indications confirmed, and landing flaps (`flaps` with value 30 or 40) indicated.
- State computed VREF, corrected target, selected speed and actual IAS together. Confirm actual IAS is stable at the corrected target within the documented tolerance; steady IAS alone does not prove a stable approach. If VREF is unknown or the speed is still an unvalidated intercept target at the gate, go around.
- `speedbrake` with value 1 (arm).
- Autobrake selected (`autobrake` with value 2, 3 or 4 for settings 1, 2 or 3); read `autobrake-position`.
- Autothrottle still engaged (`fma-autothrottle`).

## Flare and thrust retard (hands off)

Do nothing with the controls. You must **not** try to flare or pull the throttles yourself.

1. About **50 ft**: the AFDS flares automatically. `fma-pitch` changes from `G/S` to `FLARE` and the flight director bars retract. Do not disconnect the autopilot.
2. About **27 ft**: the autothrottle retards the thrust levers toward idle during the flare.
3. **Touchdown.** The autopilot stays engaged for the immediate landing and `fma-roll` `ROLLOUT` tracks the centreline.

Monitor only: `airspeed`, `vertical-speed` (negative), `height-agl`, FMA, `nav-1-localizer` and `nav-1-glideslope` dots. If FLARE and ROLLOUT do not appear when they should, treat it as a failed autoland.

## After touchdown

Autoland keeps the airplane on the centreline but is not a taxi system. You own the stopping sequence:

1. **Speedbrakes**: verify they deployed (`brakes-flaps-and-gear.speedbrake-lever` close to fully up; the armed lever deploys on touchdown).
2. **Reverse thrust**: `cockpit_engines_and_thrust` action `reverse-thrust` holds maximum reverse for 5 seconds, then releases to idle. Repeat while `flight-instruments.ground-speed` is above about 60 kt and watch `engines-and-thrust.reverser-left` and `reverser-right`; stop reversing at about 60 kt. Do not call it in the air.
3. **Autobrake** slows the airplane (`autobrake-position` shows the setting). Do not use `brakes` straight away, because manual braking can disarm it. Use `brakes` (3 s regular) or `brakes-max` in `cockpit_brakes_flaps_and_gear` only if the airplane is not decelerating enough.
4. **Disconnect the autopilot** with `ap-disconnect` in `cockpit_mcp_and_autopilot` once the airplane is slow and straight on the centreline. Do not use it on approach; to give up an approach use `to-ga-left`.
5. Read `ground-speed`, `fma-roll` and the CMD lights between steps.

## Vacate the runway

Steer on the ground with the rudder control: turn `flight-controls.joystick-override` on first (toggle: read the state), then `set-rudder-control` / `rudder-control` with a small ratio (the sign moves the nose left or right: check `heading` after the first input and correct), and return it to 0 to go straight. Control speed with `throttle` and `brakes` (`ground-speed` should be slow, about 10 to 20 kt, before any turn). Follow the chart for the exit, keep to the centreline until you turn, and stop with the parking brake (`parking-brake-toggle`, read the state first) clear of the runway. Verify `on-ground`, near-zero ground speed and destination position, then report where you stopped; the phase changes automatically.

## After-landing checklist

Once clear of the runway, or safely stopped if that is the task's endpoint, secure the airplane and read `read_checklist` category `after_landing`. Do not do cleanup during the high-speed roll or at the expense of steering. If the run is still active, an `arrived` phase does not mean these tasks are done:

- Set autobrake OFF and speedbrake DOWN; verify both positions.
- Follow the checklist for probe heat, exterior lights, engine start switches OFF, weather radar OFF, flaps UP and the appropriate transponder mode. Discover each control's schema and related reading rather than assuming a toggle's state.
- Mark each applicable item only after its action/read-back, including already-correct states you have verified. Report unavailable controls/readings and leave those items unmarked; do not invent completion.
- Re-read the sections used for this arrival, compare each returned `completed` / `total` count, and account for every outstanding line before the final report. Successful individual mark calls do not prove a section is complete. Do not backfill an airborne check from the ground or undo a safe configuration merely to manufacture a missed check.

## Go around

Go around with `to-ga-left` and follow the published missed approach if any of these happens:

- a CMD drops, LOC or G/S is lost, or the FMA disagrees with the lights;
- FLARE is not armed by 350 ft radio altitude (or ROLLOUT is not armed) and you cannot land manually with confidence;
- the approach is unstable, or the required visual references are absent at minima for the approach you are flying.
