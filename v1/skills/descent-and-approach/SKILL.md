---
name: descent-and-approach
description: "Descend the Zibo 737-800X from cruise and set up an ILS approach: VNAV or LVL CHG descent, speed and drag, altimeter at the transition, ILS tuning and identification, intercept from below, gear and flaps for a stabilised final. Use from top of descent until LOC and G/S are captured, or when you start within about 25 nm of the airport."
---

# Descent and approach

Use `fly-the-airplane` for how the tools work. Read the `descent` and `approach` checklist sections using the section ids returned by `list_checklist_categories`, and mark items as you confirm them. If you start close to the airport with the autopilot already flying, look first (`assess-flight-state`) and do not change what is already right. Do not press `lnav` or `vnav` when the FMC has no route.

For an airborne arrival, read the destination route skill, `landing` and `go-around` before changing the radios or descent target. Brief the actual runway, navigation frequency and identifier, protected intercept altitude, VREF source and missed approach; an empty FMC is not a reason to guess these. Keep the verified safe flight path while retrieving them.

## Descent

- Before top of descent, confirm the arrival and the approach, then select the permitted lower altitude on the MCP. A VNAV descent cannot begin normally while the MCP stays at the cruise altitude. Monitor path and speed; manage drag with `speedbrake` value 2 when necessary.
- Do not repeatedly press `altitude-intervention` or `speed-intervention`: they remove restrictions. If VNAV is unavailable (a stale CDU `NAV DATA OUT OF DATE` can hold cruise even with a lower MCP altitude), deliberately use `lvl-chg` or `v-s` with a verified altitude target and speed, then recover VNAV when suitable. Watch the PROG `TO T/D`.
- A short leg needs an early descent: check the path against the altitude you need at the final approach fix and be at about 160 kt before it. Do not let the speed ride up.
- Altimeter: `cockpit_altimeter` `std` at the transition level; at the transition altitude on descent `set-altimeter` with the QNH in inHg (`weather.qnh-in-hg`), then check `altimeter.setting` (the knob is clicked, so it takes a moment).
- Pressurization landing altitude: read `landing-altitude` in `hydraulics-and-air` (feet) and compare it with the destination field elevation from the chart; the cabin altitude is a different reading. `flight-altitude` is the selected FLT ALT (cruise altitude), changed with `flight-altitude-pressurization-up` / `-down` in 500 ft steps. Correct it with one call of `cockpit_hydraulics_and_air` `set-landing-altitude` (destination elevation in feet, multiples of 50; it turns the knob itself, so do not press `landing-altitude-pressurization-up` / `-down` repeatedly), then read `landing-altitude` back.
- Check the destination weather and choose a runway compatible with it, the available procedures and the autoland capability. Take the ILS frequency, identifier, magnetic course, intercept altitude, minima and missed approach from the chart. Do not invent them.

## ILS setup

- Tune and identify with `cockpit_radios_and_ils`: `set-nav-1-standby-frequency` (MHz), `nav-1-swap`, `set-nav-1-course` to the inbound course; the same for Nav 2. Verify `radios-and-ils.nav-1-frequency`, `nav-1-ident` (it must match the chart), `nav-1-course`, then `nav-1-localizer` and `nav-1-glideslope` (dots), `nav-1-dme` and `nav-1-glideslope-flag`.
- Outside localizer coverage, an empty ident can be normal: maintain the protected flight path and navigate by a verified FMC route or charted position until within coverage. On the extended centreline within range, a persistent empty ident requires a chart/route-skill check of the active frequency, standby swap and course before any APP attempt; do not diagnose a radio fault from an unverified setup.
- **Zero dots do not prove reception.** With an empty ident or invalid `nav-1-glideslope-flag` (1), zero localizer/glideslope values and zero DME are not a centred, captured ILS or zero distance to the runway. Do not descend on them or repeatedly press APP; require the matching identifier, valid guidance and the captured FMA modes below.
- `height-agl` is clearance above the terrain directly below, not height above the runway. Use QNH altitude against the chart restrictions, but monitor AGL throughout the approach: rapidly decreasing terrain clearance well before the runway is a reason to stop descending and go around, not a reason to disregard AGL.
- A radio course may not set (the reading stays 0) and `nav-1-dme` may not track distance. Read the course back; if it will not set, treat the intercept as suspect and watch the localizer dots. Use the FMC PROG `DTG` or `latitude` / `longitude` for distance.
- Set minimums, the landing lights and signs and the autobrake the checklist asks for.
- Establish runway position from charted threshold coordinates and current position or another verified navigation source. Blank `runway-and-approach.reference-airport` with zero runway length/coordinates is unavailable reference data, not a usable runway location. Do not substitute terrain AGL or an assumed elapsed distance for threshold distance.

## Intercept and configure

- Plan the join before descending: the final course starts on the extended centreline, about 10 to 15 nm out, with the aircraft below the glideslope altitude for that distance (field elevation plus about 320 ft per nm) and at about 160 to 180 kt. Arriving at 8 nm at 5,000 ft and 200 kt is too high and too fast: turn away and re-join from the correct side; do not try to capture from above.
- Keep the pattern tight around the field. Do not fly tens of nautical miles away from the centreline and back; it costs time and altitude and leaves the radios unusable.
- Capture the glideslope **from below**: hold the published intercept altitude until capture. A level `ALT HOLD` with G/S armed can be correct while waiting; lowering the MCP window does not authorise descent. Before capture, any V/S or LVL CHG descent must stop at the published altitude for your verified position, never a target near field elevation chosen just to make the airplane descend.
- **Armed is not captured:** `fma-pitch-armed` G/S with active `fma-pitch` V/S or ALT HOLD is not vertical approach guidance; an unknown FMA code is not proof of capture. Require active `fma-pitch` G/S and a sensible descent with converging glideslope deviation. A persistently full-scale indication is not a usable path: keep the protected intercept altitude and recheck the chart, rather than chasing it downward in V/S.
- Slow down early so that gear, landing flaps and the VREF-based landing speed are set before the glideslope. Verify active autothrottle speed control and actual IAS after each `set-speed`; do not keep reducing the target to make the airplane descend. Use `speedbrake` value 2 only for drag while managing descent energy; retract it before final configuration, then arm it (value 1) for landing. Deployed spoilers reduce lift and can increase sink: they are not a way to arrest an excessive descent.
- Select `app` when properly positioned: the localizer is alive (ident matches, `nav-1-localizer` within about two dots, on the final course). Verify LOC and G/S **armed** (`fma-roll-armed`, `fma-pitch-armed`), then **captured** (`fma-roll` `VOR/LOC`, `fma-pitch` `G/S`). Do not assume autoland is available merely because `app` is selected. From capture follow `ils-final-hands-off`, then `landing`.
- If the approach is not stable by about 1000 ft AGL, guidance is lost, or terrain clearance becomes unsafe before reaching the runway, follow `go-around` immediately. Do not wait for a warning horn or try to fix configuration while the airplane continues descending; use the concrete stability checks in `landing`.

## RNAV approach instead

Follow the aircraft's supported procedure: LNAV/VNAV final guidance shows **LNAV and VNAV PTH**; supported IAN guidance uses `app` with **FAC and G/P**. Identify which system this airplane supports first. An RNAV vertical path does not establish autoland capability: plan a manual landing unless the installed system explicitly supports it.
