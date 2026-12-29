# Lift Canal Toolkit

**Lift irrigation and canal design calculations in a free, offline-ready web app.**

[Open the app](https://shyamlife9-cyber.github.io/lift-canal/) · [Releases](https://github.com/shyamlife9-cyber/lift-canal/releases) · [Report an issue](https://github.com/shyamlife9-cyber/lift-canal/issues)

Lift Canal Toolkit helps field engineers with preliminary design of small lift irrigation schemes, from the river intake to the lined canal. The interface is in Hindi with English technical terms, so it can be used on site from a phone.

## Features

- Pump head, power and motor sizing
- NPSH available and cavitation margin
- Transformer, cable, main switch and starter selection
- Canal section design with a dimensioned lining drawing
- Lining quantities per metre
- Separate workflows for pump house and floating barge systems
- Works offline after the first visit

## Calculation methods

| Module | Method |
|---|---|
| Pipe friction | Hazen-Williams: `hf = 10.67 L Q^1.852 / (C^1.852 D^4.8704)` |
| Fitting losses | `hm = K v² / 2g` |
| Hydraulic power | `P = 9.81 Q H` (kW) |
| Motor rating | Pump input power plus margin, rounded up to a standard size |
| NPSH available | Atmospheric head − vapour head − suction lift − suction losses |
| Motor current | `I = 1000 P / (√3 V η pf)` |
| Canal flow | Manning: `Q = (1/n) A R^(2/3) S^(1/2)`, solved for depth |

SI units are used throughout, with discharge entered in cusec.

## Worked example

Input: discharge 5 cusec, static head 8 m, 50 m of pipe, C = 110, total K = 6, pump efficiency 85%, motor margin 10%.

| Step | Result |
|---|---|
| Discharge | 0.1416 m³/s |
| Selected pipe diameter | 350 mm |
| Velocity | 1.47 m/s |
| Friction loss | 0.39 m |
| Fitting losses | 0.66 m |
| Total head | 9.06 m |
| Hydraulic power | 12.58 kW |
| Pump input power | 14.80 kW |
| With 10% margin | 16.28 kW |
| **Standard motor** | **18.5 kW** |

## Reference standards

| Standard | Used for |
|---|---|
| IS 10430 | Lined canal design: freeboard and velocity limits |
| IS 5120, IS 6595 | Centrifugal pump requirements |
| IS 12615 | Energy-efficient induction motors |

## Assumptions and limits

- Results are estimates for preliminary design.
- Default values are shown in the app whenever an input is left blank.
- Pump selection needs the manufacturer's performance curves.
- Structural design of walls and reinforcement is not covered.

## Technology

Plain HTML, CSS and JavaScript in a single page, with a service worker for offline use. There is no build step, account or tracking code.

To run it locally, clone the repository and open `index.html` in a browser.

## Contributing

Corrections and suggestions from practising engineers are welcome. Please [open an issue](https://github.com/shyamlife9-cyber/lift-canal/issues) with your inputs, the result shown and the result you expected.

## License

[MIT](LICENSE) © 2026 Shyam Kumar Rai
