# [Handheld-TDP-Calculator-Watts-for-Your-Battery-Time](https://benchmarksetups.com/handheld-tdp-battery-life-calculator/)
Handheld TDP Calculator: Watts for Your Battery Time
The formula and a worked example
The maths is plain energy divided by time. Power in watts is energy in watt-hours divided by hours.

Usable energy (Wh) = capacity x health% x (1 - reserve%)
Average whole-device draw (W) = usable energy / hours
APU power budget (W) = average whole-device draw - other parts (W)
Play time (h) = usable energy / (APU watts + other parts watts)
Worked example with a 50 Wh battery, 100% health, 10% reserve, 3 hours and 5 W for other parts: usable energy is 50 x 1.00 x 0.90 = 45 Wh. Average draw is 45 / 3 = 15 W. The APU budget is 15 - 5 = 10 W. Check it the other way: 45 / (10 + 5) = 3 hours.

The first three steps are exact arithmetic. The "other parts" value and the idea of a constant average draw are assumptions, so the final budget is an estimate. Valve lists 40 Wh with 2 to 8 hours and a 4 to 15 W APU range for the Steam Deck. At the 2 hour end that is 20 W for the whole device, so about 5 W goes to everything except the APU at full load. That is where the 5 W default comes from. It is our own inference from published ranges, not a measurement.
