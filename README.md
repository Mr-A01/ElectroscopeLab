# ElectroLab Scientific Pro

Interactive **3D electrostatics laboratory** simulation built with Three.js.

## Live demo

**[Open the simulation](https://mr-a01.github.io/ElectroLab-Scientific-Pro/)**

## Features

- Triboelectric charging (glass–silk, ebonite–wool)
- Electrostatic **induction** with correct charge separation
- **Grounding** and charging by induction
- **Contact** charge sharing (equal-capacitance average model)
- Gold-leaf electroscope with physically motivated leaf angle
- Charge conservation tracking and automated physics tests
- Scientific data panel and experiment guide

## How to use

1. Select a rod and cloth, then **Rub**
2. **Near** — induction (leaves open, net charge stays zero)
3. **Ground → Unground → Away** — charge by induction (opposite sign)
4. **Touch** — share charge equally between rod and electroscope
5. **Reset** to start over

## Run locally

Open `index.html` in a modern browser (WebGL required). Three.js is loaded from CDN.

## License

Educational use. Model uses documented teaching approximations (equal-C contact sharing, softened induction field proxy, visual leaf scale).
