# Overview

The standard way to use the solver library (outside CLI solving), is to add the library WatneyAstrometry.Core as a dependency to your project.

[[images/core-usage-containerdiagram.png]]

A few things to note here:
- The core library only supports reading monochrome FITS files out of the box, via its built-in `DefaultFitsReader`. This can be replaced with a more advanced FITS reader by implementing the `IImageReader` interface.
- Additional image support is provided by the optional `WatneyAstrometry.ImageReaders` library, which provides an additional IImageReader implementation that can handle JPG and PNG files.
- Additionally a quad database (a set of binary-packed files) is needed to perform any solving.

# Components

The core library is comprised of these main components:
- **Solver**: the main solver, that handles the actual solving and utilizes the other components of the library.
- **DefaultStarDetector**: the default implementation of the star detector. Detects stars from an image.
- **CompactQuadDatabase**: a file-based database of quads built from catalog stars, in a compact form.
- **NearbySearchStrategy** and **BlindSearchStrategy**: providers of search patterns, for searching nearby areas of a coordinate and for full blind search.
- **DefaultFitsReader**: a simple implementation of a FITS reader that can process monochrome FITS images.

[[images/corelib-containerdiagram.png]]

