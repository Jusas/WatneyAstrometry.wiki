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

The general observation can be made that the Udoo x86 is about 10 times slower than the Ryzen Desktop PC, and the Pi4B is twice as slow or so compared to the Udoo x86. The blind solve times are long on these SoC computers but not entirely hopeless.

The general rule is the higher the star density and the lower the field radius, the more time is spent in calculations.

Sampling steps in and reduces the times significantly. However depending on the detected star count in the image and the field radius we can see that there's a point where sampling actually starts to hamper us and increases the solve times. If we compare `m31.jpg` and `m81.png`:

[[images/sampling-m31.png]]
[[images/sampling-m81.png]]

With the `m31.jpg` image we have the situation where we have lots of stars in the image (detected 7482, used for quads 1000) and a large field radius. It's easy to see that with a lot of quads formed from the stars we get a lot of comparisons. Also with a large field radius we can expect to find the result quite early as blind search moves from testing high radius to small radius. The graph is quite linear and the more sampling we throw in the faster solve we get. The image has enough stars so that enough good quality quads can be formed and even when we take 1/16 of them we still have a good number of them and have a good chance of finding a partial hit with the early groups, leading us to investigate the partial hit with the full quad set and then finding a solution. As we can see from here, the threshold of diminishing returns is not even reached at 16 sampling value, we could go even higher.

Then with the `m81.png` we have quite the opposite situation: few stars detected (189) and all of them are used for quad formation. Low field radius tells us we'll be plowing through higher field radiuses first, making a lot of calculations basically for nothing. At this point it becomes obvious that the more time we spend on the higher field radiuses, the worse the situation will come with compute time spent. At sampling value 16 splitting the ~200 quads formed from the 189 stars doesn't give us many quads to play with (200/16) and we'll be performing these searches for nothing until we get to the 0.5 - 1.0 field radius range. So at sampling 16 it's actually slightly worse than not using sampling at all because of the overhead of running some extra code. The sweet spot sits at sampling value 4, where we have enough quads per sampled search run to likely find a partial hit faster, hopefully with 1/4 or 2/4 groups already.

The default "auto" sampling value is actually 4 because of these reasons. It seems to be a somewhat reliable value, decreasing solve times significantly and should work well for the majority of cases.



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