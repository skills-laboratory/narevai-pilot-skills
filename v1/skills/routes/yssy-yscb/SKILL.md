---
name: yssy-yscb
description: "Route details for Sydney YSSY to Canberra YSCB in the Zibo 737-800X: departure, arrival, FMC legs, default performance values, Canberra ILS Y and Z navigation references and the missed approach. Use when the flight departs YSSY, arrives at YSCB or passes the fixes between them."
---

# Sydney to Canberra

Facts about the route only. How to fly each part is in the phase skills (`fmc-setup`, `before-takeoff`, `takeoff-straight-ahead`, `climb-and-cruise`, `descent-and-approach`, `landing`, `go-around`). Confirm every number against the current chart (`list_documents` with kind `chart` and the ICAO, then `read_document`); it can be a PDF that some models cannot read, in which case use the numbers here and tell the user.

## Departure

- Runway 16R at YSSY, heading about 155. SID **GROOK2** with the **WOL** transition (the database has GROOK2, not GROOK1; transitions are KADOM, STUIE, WOL), then H65 to LEECE.
- Sydney elevation and the clearance are not known to any tool; without ATC use an initial altitude consistent with the published departure restrictions and terrain.

## Arrival

- STAR **LECE1W** and **ILS Y 35** joined at MOMBI. The FMC legs run: WOL, LECE, AKLIM, EKASA, SLICK, FOXLO, MOMBI, DAMKO, RW35, without a discontinuity. After activating the route there is a discontinuity between WOL and LECE: close it as described in `fmc-setup`.
- Default performance values when nobody gives others (there is no OFP): ZFW 126.0 (thousands of pounds, from the weight readings), reserves 2.0, cost index 30, cruise FL220, takeoff flaps 5.
- The leg is short. From FL220 you need roughly a 3.5–4° path to be at the published intercept altitude at the charted distance using the selected procedure's DME reference; LVL CHG alone is too shallow. Start the descent early, use `speedbrake` value 2, and be at about 160 kt before the FAF. Do not let the speed ride to 250 or more.

## Canberra ILS RWY 35

Choose **ILS Y** or **ILS Z** explicitly and read that current chart. Do not mix the variants' distance tables, fixes, minima or equipment requirements.

- ILS/DME **ICB, 109.5 MHz**; verify the inbound magnetic course on the selected chart and read both course selectors back. **CB VOR/DME, 116.7 MHz**, is a different station.
- The **ILS Y / LOC Y** profile and altitude tables use **NM to CB DME**, not ICB DME or distance to the threshold. Obtain CB distance from a receiver tuned to CB or a supported GNSS reference to CB; do not compare `nav-1-dme` from ICB against that table. For ILS Z, verify its own chart reference and equipment requirements.
- Use the selected chart's published intercept altitude, step-down restrictions and minima. A rough 3° geometry check (threshold elevation plus about 320 ft per NM to the threshold) is not a substitute for those restrictions or active G/S capture. Aerodrome elevation is 1887 ft and runway 35 threshold elevation is 1869 ft.
- Missed approach: track 348°, climb to 5100 ft or as directed.
- Radios: ATIS 116.7 / 127.45, approach 124.5, tower 118.7 (no ATC is available here).
- For dual-channel autoland tune 109.5 into both navigation receivers and set both courses to the selected chart's inbound course; verify each read-back. If a receiver is temporarily used for CB DME during setup, restore and identify ICB on both before relying on dual-channel autoland.
- A flown attempt on ILS Y 35 lost the glideslope because of unnecessary `cmd-a` / `cmd-b` presses on final: see `ils-final-hands-off`.
