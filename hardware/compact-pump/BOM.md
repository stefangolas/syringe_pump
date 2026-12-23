# Bill of materials

Quantities are for one pump. The [printed parts](README.md#printed-parts) are
listed separately.

## Mechanical

| Item | Specification | Qty | Source |
|---|---|---:|---|
| Stepper motor | NEMA 17 bipolar, 40 mm long, 5 mm shaft, about 45 N·cm | 1 | [search](https://www.amazon.com/s?k=STEPPERONLINE+Nema+17+40mm+45Ncm+5mm+shaft) |
| Shaft coupling | Flexible, 5 mm to 5 mm | 1 | [Amazon](https://www.amazon.com/dp/B01EFFBM4I) |
| Guide rod | Hardened round shaft, 6 × 150 mm | 2 | [Amazon, 2-pack](https://www.amazon.com/dp/B08HYFWS1G) |
| Linear bearing | LM6UU, 6 × 12 × 19 mm | 2 | [search](https://www.amazon.com/s?k=LM6UU+6x12x19+linear+bearing) |
| Lead screw | Fully threaded rod, M5-0.8 × 120 mm | 1 | [search](https://www.amazon.com/s?k=M5-0.8x120mm+fully+threaded+rod) |
| Knob | M5-0.8 male thread, 50 mm stud | 1 | [search](https://www.amazon.com/s?k=M5+x+50mm+male+threaded+clamping+knob) |
| Syringe | 60 mL; see [syringe fit](README.md#before-you-print) | 1 | |

## Fasteners

| Item | Used for | Qty |
|---|---|---:|
| M3 × 20 socket-head screw | Motor mount (4), guide-rod clamps (4) | 8 |
| M3 × 16 socket-head screw | Upper clamp | 2 |
| M3 hex nut | Guide-rod clamps (4), upper clamp (2) | 6 |
| M3 flat washer | Upper clamp; have spares for the motor screws | 4 |
| M5-0.8 hex nut | Carriage drive nut (1), knob (1) | 2 |

An [M3 assortment](https://www.amazon.com/dp/B0CWXRG6VL) covers the M3 sizes,
but check that it includes eight M3 × 20 screws. M5 nuts:
[search](https://www.amazon.com/s?k=M5-0.8+hex+nuts+304+stainless).

A saved [Amazon cart](https://share-a-cart.com/get/8DYLO) holds the mechanical
parts. It was $75.11 before tax and shipping on 2026-08-23. It was made before
the fastener counts above were corrected, so check it against these tables.

## Electronics

This repository drives the pump from a Raspberry Pi. One Pi runs up to three
pumps.

| Item | Specification | Qty |
|---|---|---:|
| Raspberry Pi | With an SD card flashed as in the [main README](../../README.md#flashing-a-pi) | 1 shared |
| Stepper driver | A4988 | 1 per pump |
| Capacitor | 100 µF electrolytic, across VMOT and GND | 1 per pump |
| Motor supply | 12 V DC, sized for all motors at once | 1 shared |

See the [motor pinout](../../README.md#hardware-motor-pinout) for wiring.
