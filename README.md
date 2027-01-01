# RIS-beam-controller


Steering a radio beam with sixteen 0s and 1s.

This project models a small **reconfigurable intelligent surface (RIS)** in Python. The next stage is a Verilog controller that drives it.

## What is an RIS?

An RIS is a flat panel made of many small tiles. A radio signal hits all the tiles at once, and each tile reflects it with a phase shift that can be set electronically. With the right shifts, the reflections add up in one chosen direction.

In effect, it is a mirror for radio waves that can be aimed without moving. One use is sending a 5G or Wi-Fi signal around an obstacle to a phone that has no direct path to the transmitter.

## How the steering works

The model has 16 tiles in a row, spaced half a wavelength apart, with the signal arriving straight on.

To send the beam towards an angle θ, measured from straight out of the panel, tile `n` needs this phase:

```
phase(n) = -180° × n × sin(θ)
```

For θ = 30°, each tile is 90° out of step with its neighbour. Setting the tile phases to cancel that difference makes all 16 reflections arrive in step.

## Result 1: 1-bit control

Each tile has only two states: 0° (bit 0) or 180° (bit 1). Rounding the ideal phases for 30° gives:

```
0011 0011 0011 0011
```

![1-bit beam pattern](waveform1bit.png)

There are **two** equal beams, close to +30° and −30°, although only +30° was wanted.

**Why?** The reflected pattern is a Fourier transform of the tile values. With phases of 0° and 180°, every tile value is +1 or −1, which is real. A real signal always has a symmetric magnitude spectrum, so a beam at +30° must have a twin at −30°.

## Result 2: 2-bit control

Each tile now has four states: 0°, 90°, 180° or 270°.

![2-bit beam pattern](waveform2bit.png)

The twin beam disappears, and all 16 reflections add up fully at +30°.

## Comparison at θ = 30°

| | 1-bit | 2-bit |
|---|---|---|
| Main beams | ±30° | +30° only |
| Strength at +30° | 11.3 | 16 |
| Relative power at +30° | 50% (−3 dB) | 100% |
| Control bits for 16 tiles | 16 | 32 |

2-bit control gives a stronger, single beam, but needs twice as many control bits and more complex tiles.

30° is a convenient angle, because every phase it needs is a multiple of 90°. At most other angles, a 2-bit surface also has to round its phases and loses some strength.

## Model limits

This is an ideal model. It assumes identical, lossless tiles that reflect equally in all directions and do not affect each other. It has not been tested on hardware.

## Run it

Open the notebook in Google Colab or Jupyter and run all the cells. It needs `numpy` and `matplotlib`.

## Roadmap

- [x] Model 1-bit beam steering in Python
- [x] Compare 1-bit and 2-bit control
- [ ] Write a Verilog controller: angle select → lookup table → shift register → 16 control bits
- [ ] Check the Verilog output against the Python model in a testbench
- [ ] Add space-time coding, where tiles switch periodically to steer new frequencies

## Further reading

- Zhang et al., [Space-time-coding digital metasurfaces](https://pmc.ncbi.nlm.nih.gov/articles/PMC6194064), Nature Communications, 2018
- Heinrichs et al., [Open Source Reconfigurable Intelligent Surface for the Frequency Range of 5 GHz WiFi](https://arxiv.org/abs/2307.06868), 2023

## Author

Manjari Majumdar, B.Tech Electrical and Electronics Engineering, SRM Institute of Science and Technology, Chennai
