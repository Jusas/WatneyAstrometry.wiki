# Solver performance

The solver is mostly dependent on CPU. Memory consumption is somewhat low/decent, depending on the image size. Disk IO is also required, as the catalog star quad data is constantly read from the database files. As many kind of different devices are used in astrophotography your mileage may vary. Generally though, the beefier the CPU, the faster the solves will be.

I made some simple testing to get some idea of the performance using three different devices I have:
- Desktop PC: Ryzen 3800X @3.9 GHz 8-core CPU, 32Gb memory, Sata SSD
- Udoo x86 PC: Intel Pentium N3710 @1.6 GHz CPU, 8Gb memory, eMMC storage
- Raspberry Pi 4B: Broadcom BCM2711, Quad core Cortex-A72 (ARM v8) 64-bit SoC @ 1.5GHz, Kingston 256 Gt microSD card UHS-I (U3)

# Nearby solve performance

Nearby solve strategy is quite simple: with a given center coordinate, search area radius and assumed FOV, we try to solve first using the center point and if it fails, we create a search areas around the center point that covers the given search area radius and run the solve on each of these search areas. Usually if the coordinate is a good estimate and the image is good, not many search iterations are required.

As there are very few search iterations made with nearby solves, with slower CPUs much of the CPU time is actually spent on the initial image reading and star detection rather than running the solve algorithms.

Using a sample FITS image (m31.fits) I ran the same solve on the three devices:
```
watney-solve -i ./m31.fits -s 10 --log-stdout --extended -d 36 -r 7 -m -f 2
```
The search ran 9 iterations, until it found the right spot.
The result was as follows:

[[images/nearby.png]]

On the desktop PC, less than 100ms was actually used in the solving process, the majority of the time spent was in star detection and quad formation routines. All in all, the process is fast and usable on all of the test platforms.

# Blind solve performance