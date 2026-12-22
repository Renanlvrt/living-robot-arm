# Living robot arm

A desk robot arm with 4 motors that holds a phone and moves it for you.

**Status: prototype. Nothing has been printed or powered yet.** The guide, the fit of the parts and the cable movement have only been checked on a computer.

![3D render of the arm](docs/pictures/picture_1_cover.png)

## See it in 3D

Open these in a browser on a computer. Drag to turn, scroll to zoom.

| Page | What it shows |
|---|---|
| [Building guide](https://renanlvrt.github.io/living-robot-arm/building_guide.html) | Every step from loose parts to the finished arm, with the wiring plan |
| [Live demo](https://renanlvrt.github.io/living-robot-arm/live_demo.html) | How it should move |
| [Paper bellows](https://renanlvrt.github.io/living-robot-arm/paper_bellows.html) | The optional folded paper neck cover |

To use them offline, download the repo (green **Code** button, **Download ZIP**) and open the files in `docs/`.

## Wiring

![Wiring plan](docs/pictures/wiring_plan.png)

The neck cables were simulated through the full turn of each joint and never go tight. Leave 8.5 cm of cable between each lower motor plug and its clip, and tape the spare above the clip.

## Files

- `docs/`: the 3D pages
- `models/`: every printed part as STL
- `print/all_4_beds.3mf`: all parts on 4 beds, for Bambu Studio (X1 Carbon, 0.4 nozzle, PLA). About 22 hours and 930 g in total.
- `print/paper_bellows_test.pdf`: small test piece for the paper cover

Print beds 1 and 4 first. Wait with beds 2 and 3 until the real motor and board have been measured.

## Main parts

- 4 × Feetech ST3250-C001 servo (12 V)
- Waveshare Bus Servo Adapter (A)
- Mean Well 12 V 5 A power brick
- 4 × 20 cm servo cable
- Laptop with a USB-C data cable
