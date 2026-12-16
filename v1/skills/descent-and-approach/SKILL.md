---
name: descent-and-approach
description: "Descend the Zibo 737-800X from cruise and set up an ILS approach: VNAV or LVL CHG descent, speed and drag, altimeter at the transition, ILS tuning and identification, intercept from below, gear and flaps for a stabilised final. Use from top of descent until LOC and G/S are captured, or when you start within about 25 nm of the airport."
---

# Descent and approach

Use `fly-the-airplane` for how the tools work. Read the `descent` and `approach` checklist sections (`read_checklist` with `category`) and work through their challenge/response pairs, not just the radio and autopilot items. If you start close to the airport with the autopilot already flying, look first (`assess-flight-state`) and do not change what is already right. Do not press `lnav` or `vnav` when the FMC has no route.

## Complete preparation while level

Use the safe level intercept to finish these items, with a flight-instrument scan between tasks. Perform each applicable action, read its result and mark its checklist item immediately; a retrospective list after touchdown cannot recover omitted preparation.

- **Landing altitude and system annunciator:** verify pressurization landing altitude against field elevation; perform the checklist's annunciator recall and inspect the resulting cautions. Merely reading flight instruments or clearing a caution is not recall.
- **Approach REF / VREF:** open the FMC if it is at MENU, use `cockpit_fmc_cdu` `init-ref` and the displayed index/line-select labels to reach APPROACH REF, and read `fmc-cdu` after each step. Check gross weight and units against `takeoff-data`, select the intended landing flap setting and enter/accept its computed VREF in the selected flap/speed field; read the page back. An empty route is not a reason to skip landing performance. If the page is unavailable, obtain weight/configuration-dependent VREF from documented performance data and report the unavailable entry rather than marking it complete. Record VREF and its documented speed correction separately from the intermediate intercept speed.
- **Minimums:** select the chart's permitted minima and the correct radio/barometric mode, set the value, and verify both mode and value. Reading minima on a chart does not set the cockpit minimums.
- **Approach systems:** verify QNH and STD deselected, landing lights and passenger signs appropriate to the approach, and RNP if the selected procedure requires it. For a normal flaps 30/40 landing, do not select a flaps-15 GPWS inhibit just to satisfy a conditional line.
- **Radios and autobrake:** complete the setup and read-backs below. Re-read both checklist categories before intercept; resolve each outstanding applicable item or identify the exact missing control/reading with `report_issue`. Leave unmet or inapplicable items unmarked and explain them; never claim them solely to complete a section.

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
- `height-agl` is height above the terrain directly below, not above the runway. Use QNH altitude for chart constraints, but monitor `height-agl` throughout for terrain clearance. Low or rapidly falling terrain clearance before the field with no captured vertical guidance is a reason to stop the approach and execute `go-around`, not to wait for G/S; prioritise terrain clearance over recapture.
- A radio course may not set (the reading stays 0) and `nav-1-dme` may not track distance. Read the course back; if it will not set, treat the intercept as suspect and watch the localizer dots. Use the FMC PROG `DTG` or `latitude` / `longitude` for distance.
- Finish the preparation checklist above before committing to final; minimums, lights and signs are separate from radio setup.

## Intercept and configure

- Plan the join before descending: use the chosen chart's intercept altitude, distance reference and altitude table. A 3° path rises about 320 ft per nm from the threshold, not necessarily from the DME station; do not mix ILS Y and Z distances or substitute LOC step-down minima for glidepath altitudes. Be at about 160 to 180 kt with suitable flaps. If already level below the slope on extended final, retain the safe intercept altitude while preparing; arriving below the slope is normal. If too high or fast to establish safely, turn away and re-join rather than capture from above.
- Keep the pattern tight around the field. Do not fly tens of nautical miles away from the centreline and back; it costs time and altitude and leaves the radios unusable.
- Capture G/S **from below by remaining level**, not by descending farther below it. Keep a chart-supported intercept altitude and verify active `fma-pitch` `ALT HOLD` until the slope reaches the airplane. `fma-pitch-armed` `G/S` is only armed; descent is authorised by active `fma-pitch` `G/S`, not by LOC capture, a negative dot value or APP selection. If altitude versus the correct chart confirms you are below the slope, descending moves you away from capture.
- If the airplane descends before G/S capture or the active pitch FMA is blank, do not continue monitoring passively or chase the slope with lower MCP altitudes, LVL CHG or V/S. Restore a verified altitude hold only while terrain clearance permits; otherwise go around. After capture verify a steady descent, speed, deviations and clearance on each scan.
- Slow and configure during the level intercept, not after waiting for G/S capture. Select speeds in steps, extend flaps within the documented limits and verify actual IAS and flap position; an MCP target is not proof of deceleration. Obtain weight-dependent VREF from the Approach REF page or documented performance data, and complete gear, landing flaps and VREF plus correction before glideslope intercept and no later than the stabilised gate in `landing`. Use `speedbrake` value 2 only as permitted by configuration limits and arm it (value 1) for landing.
- Select `app` when properly positioned: the localizer is alive (ident matches, `nav-1-localizer` within about two dots, on the final course). Verify LOC and G/S **armed** (`fma-roll-armed`, `fma-pitch-armed`), then **captured** (`fma-roll` `VOR/LOC`, `fma-pitch` `G/S`). Do not assume autoland is available merely because `app` is selected. From capture follow `ils-final-hands-off`, then `landing`.
- If the approach is not stable by about 1000 ft AGL, or guidance is lost, follow `go-around`.

## RNAV approach instead

Follow the aircraft's supported procedure: LNAV/VNAV final guidance shows **LNAV and VNAV PTH**; supported IAN guidance uses `app` with **FAC and G/P**. Identify which system this airplane supports first. An RNAV vertical path does not establish autoland capability: plan a manual landing unless the installed system explicitly supports it.
