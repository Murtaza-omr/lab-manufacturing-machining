# References — LAB 37 Manufacturing & Advanced Machining Engineering Lab

- Groover, M. P. — *Fundamentals of Modern Manufacturing*: machining relations (N = 1000·Vc/(π·D), feed, MRR), Taylor tool life, process capability, injection moulding clamp/shot basics, sheet-metal bending. Educational use; constants such as kc are user inputs here, not handbook values.
- Kalpakjian, S. & Schmid, S. R. — *Manufacturing Engineering and Technology*: cutting mechanics and specific cutting force, theoretical surface roughness, weld heat input, bend allowance/deduction and air-bending force concepts.
- Boothroyd, G. — machining and tool-life background.
- Taylor, F. W. (1907) — "On the Art of Cutting Metals": original empirical tool-life relation V·T^n = C. Here n and C are user-entered or fitted from user CSV data; extrapolation beyond calibration is flagged.
- ISO 3685 (tool-life testing for single-point turning tools) and ISO 4287 (surface texture terms, Ra): **concepts only** — this lab does not conform to either standard and does not claim to.
- Tolerance stack-up: worst case ±Σt and RSS ±√(Σt²); RSS assumes independent, centred, normally distributed components. Cp/Cpk and Φ yield/PPM assume a stable normal process.
- Injection cooling: 1-D plate solution t = s²/(π²α)·ln[(8/π²)(Tm−Tw)/(Te−Tw)], constant properties, labelled simplified — not a mould-flow simulation.
- FDM: volumetric flow Q = v·w·h with path-length-based time and simplified effective-fill mass — labelled estimate, no G-code/slice reading.

Developer: MURTAZA — المطور مرتضى / Developer Mortada.
