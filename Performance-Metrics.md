# Solver performance

The solver is mostly dependent on CPU. Memory consumption is somewhat low/decent, depending on the image size. Disk IO is also required, as the catalog star quad data is constantly read from the database files. As many kind of different devices are used in astrophotography your mileage may vary. Generally though, the beefier the CPU, the faster the solves will be. It's tough to say whether or not the disk IO becomes a bottleneck with SD cards as I did not have the hardware to test that out properly.

# Benchmarking setup

I made some simple testing to get some idea of the performance using three different devices/setups I have:
- Desktop PC (x64): Ryzen 3800X @3.9 GHz 8-core CPU, 32Gb memory, Sata SSD, Windows 10
- Udoo x86 PC (x64): Intel Pentium N3710 @1.6 GHz Quad core CPU, 8Gb memory, eMMC storage, Ubuntu Linux
- Raspberry Pi 4B (arm64): Broadcom BCM2711, Quad core Cortex-A72 (ARM v8) 64-bit SoC @ 1.5GHz, 8Gb memory, Kingston 256 Gt microSD card UHS-I (U3), Ubuntu Mate Linux

A source material of 6 images was prepared:

| Image | Size | Field radius | Star density |
|---|---|---|---|
| m31.jpg | 4479x3375 | 1.87 | High |
| m81.png | 1128x834 | 0.46 | Low |
| ic1795.fits| 4656x3520 | 0.47 | Medium |
| m106.fits | 4656x3520 | 1.95 | Low |
| ngc7331.fits | 1392x1040 | 0.76 | Medium |
| veil1.fits | 4656x3520 | 1.94 | High |

The test image package [can be downloaded here]().

The material represents a wide range of properties and we can make some interesting observations because of this.
Testing was performed with both nearby and blind solve modes. Quad sampling was used in blind solves but was ignored for nearby solves as the performance differences are relatively insignificant when the number of search iterations is low.

Other things to keep in mind is that there is a little overhead in running a .NET 6 self-contained program. Not much, but probably mostly noticeable in startup times and since the program is invoked to solve a single image the overhead is always present.

# Nearby solve performance

Nearby solve strategy is quite simple: with a given center coordinate, search area radius and assumed field radius (or an estimated range of low-high field radius), we try to solve first using the center point and if it fails, we create a search areas around the center point that covers the given search area radius and run the solve on each of these search areas. Usually if the coordinate is a good estimate and the image is good, not many search iterations are required.

As there are very few search iterations made with nearby solves, with slower CPUs much of the CPU time is actually spent on the initial image reading and star detection rather than running the solve algorithms.

This said, nearby solve performance isn't much of an issue. Generally either the solution is found very quickly, or not at all.

The first chart shows the nearby performance scale. The 6 images were all solved with a few degrees offset input coordinates, with the three devices and then per each device the results of the 6 images were averaged:

[[images/nearby.png]]

The breakdown of time spent on average was:

[[images/nearby2.png]]

On the desktop PC, ~500ms was actually used in the solving process, the majority of the time spent was image reading and star detection routines. Note that FITS is by far the fastest to read because the data is plain uncompressed bytes and that barely registered in time spent. Jpeg and PNG clearly take significantly more time to read and actually contribute 99% to the average here. All in all, the process is fast and usable on all of the test platforms.

# Blind solve performance

Getting blind solving to be performant is a challenge. A lot of optimizations have already been made but there's no doubt room for further improvement. On a performant desktop, the performance is ok but when we head to SoC CPU territory like the Udoo x86 and RPi we can see a drastic difference. The solver was run with these params:
```
watney-solve -i <image> --min-radius 0.5 --max-radius 8 --sampling <1, 2, 4, 8, 16>
``` 
The default value of 1 was used for the `x` (`--lower-density-offset`) and `y` (`--higher-density-offset`), meaning one additional higher quad density pass and one lower density pass (passes are sets of star quads in the database, density based). The default value of 1 has been selected as a compromise to ensure matches are found in earlier iterations, while running more quad comparisons also takes more time. In these 3-pass solver runs there are roughly 3 times the amount of quads to calculate comparisons against, which makes it slower but also makes the likelihood of finding a match better.

Sampling was tested using values 1 (no sampling), 2, 4, 8 and 16. Sampling is a process that selects only a fraction of the quads formed from detected stars and runs the comparison on them (e.g. with sampling 2 it forms 2 groups of quads, i.e. 1/2, 2/2 and then runs the comparison against catalog quads first with group 1, then with group 2. If a solution is found using group 1, we've just halved the number of needed comparisons, saving significant computing time).

[[images/blind-perf.png]]

The results were as follows (times in HH:mm:ss,fff):

__Single pass blind solve__
| Image | Field radius (deg) | Ryzen win-x64 | Udoo linux-x64 | Pi 4B linux-arm64 |
|---|---|---|---|---|
| heart-nebula.jpg | 0,40 | 00:00:13,48 | 00:06:58,47 | 00:15:23,77 |
| ic1795.fits🔴 | 0,47 | 00:00:28,81 | 00:09:52,32 | 00:20:34,97 |
| m31.fits | 1,94 | 00:00:00,69 | 00:00:05,00 | 00:00:07,33 | 
| m33_green.fits | 1,94 | 00:00:00,45 | 00:00:03,43 | 00:00:07,20 | 
| m81.png | 0,46 | 00:00:05,76 | 00:01:36,75 | 00:03:39,28 | 
| ngc1491.fits | 0,47 | 00:00:12,87 | 00:05:26,22 | 00:12:41,26 | 
| ngc383.fits🔴 | 0,47 | 00:00:04,48 | 00:01:08,72 | 00:01:54,20 | 
| ngc7331.fits | 0,76 | 00:00:05,15 | 00:01:34,86 | 00:04:35,40 | 
| ngc925.fits | 0,47 | 00:00:05,25 | 00:01:04,92 | 00:03:25,78 | 
| veil1.fits | 1,94 | 00:00:00,77 | 00:00:05,65 | 00:00:11,11 | 

🔴 _did not solve_


__3-pass blind solve__
| Image | Field radius (deg) | Ryzen win-x64 | Udoo linux-x64 | Pi 4B linux-arm64 |
|---|---|---|---|---|
| heart-nebula.jpg | 0,40 | 00:00:32,71 | 00:12:40,48 | 00:30:47,37 |
| ic1795.fits | 0,47 | 00:00:31,52 | 00:08:52,47 | 00:17:21,36 |
| m31.fits | 1,94 | 00:00:00,81 | 00:00:05,55 | 00:00:11,96 |
| m33_green.fits | 1,94 | 00:00:00,57 | 00:00:04,92 | 00:00:09,82 |
| m81.png | 0,46 |00:00:17,62 | 00:05:06,97 | 00:10:30,08 |
| ngc1491.fits | 0,47 |00:00:33,77 | 00:13:29,79 | 00:24:04,91 |
| ngc383.fits | 0,47 | 00:00:05,09 | 00:01:02,09 | 00:03:04,64 |
| ngc7331.fits | 0,76 |00:00:14,57 | 00:07:28,15 | 00:12:40,98 |
| ngc925.fits | 0,47 |00:00:15,18 | 00:05:36,63 | 00:12:02,15 |
| veil1.fits | 1,94 |00:00:01,00 | 00:00:08,51 | 00:00:17,26 |

And as graphs:

[[images/blind-0.png]]
[[images/blind-1.png]]

The differences are quite significant. Whereas the `heart-nebula.jpg` was perhaps the slowest to solve, it's still not agonizing slow on a modern desktop PC, clocking in at ~32 seconds to solve. But when you try to crunch the numbers with a Raspberry Pi, it turns into over 30 minutes. That's pretty rough. Also notice how the times were significantly lower when no additional quad passes were used, but it also resulted in not being able to solve two of the images.

So with less capable hardware the blind solving is not really usable. Nearby solve is however very usable.

# Using Sampling

Sampling is a method where instead of getting all the catalog star quads in range of our search area and comparing them to our image star quads, we only get a percentage of the quads in the database and perform the comparisons on them. So for example, if we set sampling to 4, we will only take the first 25% of the quads the database has in that area and perform our calculations on them. The idea behind this is very simple: the less calculations we need to make, the faster the process. Since in blind solves we have a heap of calculations, limiting the number of quads will significantly drop the number of calculations made. This obviously comes at a cost: we're dropping a good chunk of our reference material, and may not get a solution. So in order to not fail the solves, we do not give up if we can't find a solution and instead use this sampled round of solves as a "guideline":

- First round: for each search area defined by the search strategy, take the sampled amount of quads from the database and run comparisons for the image quads. If a sufficient set of matches is found then good, perform preliminary solution calculations and if it's looking good, we perform the improved solution calculation with sampling turned off to have all database quads in play. A solution is either found or not found.
- Second round: only if the solution was not found with sampled quads, we perform an additional round: we've gathered all the search areas that produced at least one quad match (our best candidates) and we'll run matching again for those areas, this time with sampling turned off. Since we already had some matches in these areas, chances are that one of these will produce us a solution. A solution is either found or not found.
- Third round: only if the solution was still not found, we'll run matching again for the rest of the search areas, with sampling turned off. This is our last round, hoping to find a possibly missed solution without sampling.

So in the end we're still running a full search and have just added an additional sampled round to our search, unless of course we find a solution or good candidates with the sampled round, in which case we've just saved calculations and time.

Running a quick benchmark on a desktop PC, here's how the solve times compare with no sampling (100% of database quads) vs 4-sampling (25%) vs 8-sampling (12.5%):

| Image | Field radius (deg) | No Sampling | Sampling (4) | Sampling (8) |
|-------|--------------------|-------------|--------------|--------------|
| heart-nebula.jpg | 0,40 | 00:00:32,71 | 00:00:09,25 | 00:00:05,43
| ic1795.fits | 0,47 | 00:00:31,52 | 00:00:09,21 | 00:00:09,88
| m31.fits | 1,94 | 00:00:00,81 | 00:00:02,08 | 00:00:01,38
| m33_green.fits | 1,94 | 00:00:00,57 | 00:00:00,46 | 00:00:00,99
| m81.png | 0,46 | 00:00:17,62 | 00:00:10,00 | 00:00:23,25
| ngc1491.fits | 0,47 | 00:00:33,77 | 00:00:09,07 | 00:00:05,33
| ngc383.fits | 0,47 | 00:00:05,09 | 00:00:04,22 | 00:00:03,22
| ngc7331.fits | 0,76 | 00:00:14,57 | 00:00:17,04 | 00:00:09,32
| ngc925.fits | 0,47 | 00:00:15,18 | 00:00:04,95 | 00:00:06,33
| veil1.fits | 1,94 | 00:00:01,00 | 00:00:05,88 | 00:00:03,25

And as a graph:

[[images/sampling-perf.png]]

As you can see, pros and cons here. The biggest problem of course still is that if we don't find a match with the sampled quad data, we're adding to our solve times. The smaller the sampling value is the less we're reducing calculations but the higher chance of getting a solve. The larger the value is the less quads we're using, making the sampled round faster but also reducing odds of getting a solve because of not having a large enough set of quads to compare to. I would say that at the moment, the sweet spot sits between values 4-8. Going below 4 can add substantial times to solves that do not succeed to get solved during the sampled round and going above 8 reduces the amount of quads for comparison so significantly that it's simply not working in the majority of cases anymore.