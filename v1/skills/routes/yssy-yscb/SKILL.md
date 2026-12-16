---
name: yssy-yscb
description: "Route details for Sydney YSSY to Canberra YSCB in the Zibo 737-800X: runway 16R, SID GROOK2 WOL, STAR LECE1W, the FMC legs, default performance values, the Canberra ILS Y runway 35 chart references and the missed approach. Use when the flight departs YSSY, arrives at YSCB or passes the fixes between them."
---

# Sydney to Canberra

Facts about the route only. How to fly each part is in the phase skills (`fmc-setup`, `before-takeoff`, `takeoff-straight-ahead`, `climb-and-cruise`, `descent-and-approach`, `landing`, `go-around`). Confirm every number against the current chart with the available documentation tools (`search_docs`, then `read_docs`). Match the approach variant and distance reference; do not mix ILS Y and ILS Z tables. If the chart cannot be read, use only matching verified references here and tell the user.

## Departure

- Runway 16R at YSSY, heading about 155. SID **GROOK2** with the **WOL** transition (the database has GROOK2, not GROOK1; transitions are KADOM, STUIE, WOL), then H65 to LEECE.
- Sydney elevation and the clearance are not known to any tool; without ATC use an initial altitude consistent with the published departure restrictions and terrain.

## Arrival

- STAR **LECE1W** and **ILS Y 35** joined at MOMBI. The FMC legs run: WOL, LECE, AKLIM, EKASA, SLICK, FOXLO, MOMBI, DAMKO, RW35, without a discontinuity. After activating the route there is a discontinuity between WOL and LECE: close it as described in `fmc-setup`.
- Default performance values when nobody gives others (there is no OFP): ZFW 126.0 (thousands of pounds, from the weight readings), reserves 2.0, cost index 30, cruise FL220, takeoff flaps 5.
- The leg is short. From FL220, start descent early enough to meet the charted entry altitude at the entry fix; LVL CHG alone may be too shallow. Manage drag with `speedbrake` value 2 and be at about 160 kt before the FAF. An arrival loaded already near the intercept altitude needs a position/profile check, not an automatic further descent.

## Canberra ILS Y or LOC Y RWY 35

Chart `SCBII02-186`, 19 Mar 2026; confirm against the current chart and installed navigation data.

- ILS/DME **ICB, 109.5 MHz**, final course **348° magnetic**. The DME is paired with the ILS, so `nav-1-dme` is the distance to ICB. The CB VOR/DME is 116.7 and is not the ILS.
- Required: DME or GNSS. This chart's profile uses **CB DME**, or GNSS distance to CB, not ICB DME. Do not insert `nav-1-dme` from the ICB receiver into a CB table or treat it as threshold distance; independently verify the reference.
- Fixes, **CB DME / distance to threshold 35**: MENZI 14.9 / 12.9 nm (5400 ft entry), KATIA 12.9 / 10.9 (5100 ft LOC procedure), MOMBI 10.9 / 8.9 (4600 ft LOC procedure), DAMKO 5.8 / 3.8 (3100 ft LOC procedure). Do not select a downstream fix altitude before the applicable segment permits descent. MOMBI holding: max 170 kt at 5100 ft, 210 kt at 5600 ft; confirm the published holding limits.
- Separate 3° **path checks by CB DME**: 5400 ft at 12.9, 5110 at 12.0, 4760 at 10.9, 4470 at 10.0, 3810 at 7.9, 3460 at 6.8 and 3140 at 5.8. These checks do not replace segment minimum altitudes. From a permitted level altitude near 5100 ft, the path reaches the airplane at about 10 nm to the threshold (about 12 CB DME); hold the safe intercept altitude until active `G/S` captures.
- Minima: ILS CAT I 2170 ft (301 ft above the threshold) with RVR 750 m; LOC only 2700 ft. Aerodrome elevation 1887 ft, threshold 35 elevation 1869 ft.
- Missed approach: track 348°, climb to 5100 ft or as directed.
- Radios: ATIS 116.7 / 127.45, approach 124.5, tower 118.7 (no ATC is available here).
- Tune 109.5 into Nav 1 and Nav 2 with course 348. On the simulator `set-nav-1-course` did not always take and a zero course biased APP and contributed to a lateral excursion after touchdown: read it back and confirm 348.
- A flown attempt on ILS Y 35 lost the glideslope because of unnecessary `cmd-a` / `cmd-b` presses on final: see `ils-final-hands-off`.
