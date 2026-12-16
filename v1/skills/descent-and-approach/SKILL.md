---
name: descent-and-approach
description: "Descend the Zibo 737-800X from cruise and set up an ILS approach: VNAV or LVL CHG descent, speed and drag, altimeter at the transition, ILS tuning and identification, intercept from below, gear and flaps for a stabilised final. Use from top of descent until LOC and G/S are captured, or when you start within about 25 nm of the airport."
---

# Descent and approach

Use `fly-the-airplane` for how the tools work. Read the `descent` and `approach` checklist sections (`read_checklist` with `category`) and mark items as you confirm them. If you start close to the airport with the autopilot already flying, look first (`assess-flight-state`) and do not change what is already right. Do not press `lnav` or `vnav` when the FMC has no route.

## Near-field takeover: position before descent

- An airborne arrival is not automatically a cruise descent. Establish QNH altitude, the current approach segment, its minimum altitude and distance to the correct chart reference before lowering the MCP. Hold a terrain-safe level altitude, or climb to the required segment altitude; a lower altitude at a later fix is not permission to descend there now.
- Keep station DME, distance to a named fix and distance to the threshold separate. Check which station the chart uses. Cross-check radio distance with position and the destination runway coordinates in `runway-and-approach` (verify the reference airport/runway first), especially when the FMC has no route.
- `height-agl` is terrain clearance, not height above the runway. Use QNH altitude minus threshold elevation for runway-relative height and compare altitude with the chart at the verified distance. Low or fluctuating AGL while still far out means high terrain, not an imminent landing. If AGL falls to about 1000 ft without a verified safe approach path, go around immediately; do not wait for minima or a warning horn.

## Descent

- Before top of descent, confirm the arrival and the approach, then select the permitted lower altitude on the MCP. A VNAV descent cannot begin normally while the MCP stays at the cruise altitude. Monitor path and speed; manage drag with `speedbrake` value 2 when necessary.
- Do not repeatedly press `altitude-intervention` or `speed-intervention`: they remove restrictions. If VNAV is unavailable (a stale CDU `NAV DATA OUT OF DATE` can hold cruise even with a lower MCP altitude), deliberately use `lvl-chg` or `v-s` with a verified altitude target and speed, then recover VNAV when suitable. Watch the PROG `TO T/D`.
- A short leg needs an early descent: check the path against the altitude you need at the final approach fix and be at about 160 kt before it. Do not let the speed ride up.
- Altimeter: `cockpit_altimeter` `std` at the transition level; at the transition altitude on descent `set-altimeter` with the QNH in inHg (`weather.qnh-in-hg`), then check `altimeter.setting` (the knob is clicked, so it takes a moment).
- Pressurization landing altitude: read `landing-altitude` in `hydraulics-and-air` (feet) and compare it with the destination field elevation from the chart; the cabin altitude is a different reading. `flight-altitude` is the selected FLT ALT (cruise altitude), changed with `flight-altitude-pressurization-up` / `-down` in 500 ft steps. Correct it with one call of `cockpit_hydraulics_and_air` `set-landing-altitude` (destination elevation in feet, multiples of 50; it turns the knob itself, so do not press `landing-altitude-pressurization-up` / `-down` repeatedly), then read `landing-altitude` back.
- Check the destination weather and choose a runway compatible with it, the available procedures and the autoland capability. Take the ILS frequency, identifier, magnetic course, intercept altitude, minima and missed approach from the chart. Do not invent them.

## ILS setup

- Tune and identify with `cockpit_radios_and_ils`: `set-nav-1-standby-frequency` (MHz), `nav-1-swap`, `set-nav-1-course` to the inbound course; the same for Nav 2. Verify `radios-and-ils.nav-1-frequency`, `nav-1-ident` (it must match the chart), `nav-1-course`, then `nav-1-localizer` and `nav-1-glideslope` (dots), `nav-1-dme` and `nav-1-glideslope-flag`.
- The localizer is receivable only on the approach side: an empty ident away from the final course is not a reason to scan frequencies. If it stays empty on the extended centreline within range, read the chart again.
- The localizer and glideslope appear only near the final course and within about 25 nm of the runway. An empty ident, `nav-1-localizer` 0.0 and `nav-1-glideslope-flag` 1 farther out or off the course are normal, not a fault. Do not stop the flight because of them: navigate with the FMC (`LEGS`, PROG `DTG`) and check the radio again once you are established on the final course.
- A radio course may not set (the reading stays 0) and `nav-1-dme` may not track distance. Read the course back; if it will not set, treat the intercept as suspect and watch the localizer dots. Use the FMC PROG `DTG` or `latitude` / `longitude` for distance.
- Set minimums in the chart's reference: a barometric DA uses QNH altitude, not radio height above intervening terrain. Set landing lights, signs and autobrake; read back each state. Obtain VREF for the actual landing weight and flap setting from the FMC APPROACH REF page before marking that item; a selected speed is not a verified VREF.

## Intercept and configure

- Plan the join before descending: the final course starts on the extended centreline, about 10 to 15 nm out, with the aircraft below the glideslope altitude for that distance (threshold elevation plus about 320 ft per nm to the threshold) and at about 160 to 180 kt. Arriving at 8 nm at 5,000 ft and 200 kt is too high and too fast: turn away and re-join from the correct side; do not try to capture from above.
- Keep the pattern tight around the field. Do not fly tens of nautical miles away from the centreline and back; it costs time and altitude and leaves the radios unusable.
- Capture the glideslope **from below**: hold the published terrain-safe intercept altitude until the 3° path reaches it (about 320 ft above the threshold per nautical mile to the threshold). Do not descend in V/S to chase a glideslope that is above you; this takes you farther below the path and toward terrain. Respect segment minima even if a rough geometric path calculation is lower.
- Determine above/below using chart altitude and verified distance, not a guessed sign convention. A full-scale glideslope pointer (about 2.5 dots), a valid signal flag or a centred localizer does not prove vertical guidance. With `fma-pitch` still `V/S` or `ALT HOLD` and `fma-pitch-armed` `G/S`, capture has **not** happened. Stop an unsupported descent while terrain clearance permits; if below a published segment minimum or unable to reconcile position and guidance, follow `go-around`, not another monitoring-only cycle.
- Slow down early so that gear, landing flaps and the landing speed are set before the glideslope. The autothrottle holds the selected speed, so use `set-speed` in steps and extend the flaps within their limits (see `landing`). Use `speedbrake` value 2 for drag and arm it (value 1) for landing.
- Select `app` when properly positioned: the localizer is alive (ident matches, `nav-1-localizer` within about two dots, on the final course). Verify LOC and G/S **armed** (`fma-roll-armed`, `fma-pitch-armed`), then **captured** (`fma-roll` `VOR/LOC`, `fma-pitch` `G/S`). Do not assume autoland is available merely because `app` is selected. From capture follow `ils-final-hands-off`, then `landing`.
- By about 1000 ft AGL, require the verified approach path, landing configuration and target speed. For an ILS, require active `VOR/LOC` and active `G/S`, not merely armed G/S. If any is missing, or guidance is lost, follow `go-around`; do not carry V/S toward the ground expecting an automatic flare.

## RNAV approach instead

Follow the aircraft's supported procedure: LNAV/VNAV final guidance shows **LNAV and VNAV PTH**; supported IAN guidance uses `app` with **FAC and G/P**. Identify which system this airplane supports first. An RNAV vertical path does not establish autoland capability: plan a manual landing unless the installed system explicitly supports it.
