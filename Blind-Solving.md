In blind solves we have little to no idea where the field center is, and so we must search the entire sky to find out the coordinates. This is what makes it so much slower than nearby solves.

# Blind parameters

Minimum parameters example:
```
watney-solve blind --image andromeda.png --min-radius 0.5 --max-radius 8
```
You may also just run `watney-solve blind` to get the list of available parameters.

For reference, the parameters available in blind solve are:
| Parameter | Description |
|-----------|-------------|
|  --min-radius |                  Required. The minimum field radius (in degrees) the solver may use in search. Must be > 0.  |
|  --max-radius  |                     Required. The maximum field radius (in degrees) the solver may use in search. Must be <= 30. Search starts at max radius, and radius is divided by 2 until min-radius is reached. |
|  --east-first    |                 (Default: true) Scan Eastern side of the sky first. |
|  --west-first |  (Default: false) Scan Western side of the sky first (overrides east-first). |
|  --north-first    |                 (Default: true) Scan Northern side of the sky first. |
|  --south-first |  (Default: false) Scan Southern side of the sky first (overrides north-first). |
|  -p, --use-parallelism   |       (Default: true) Use parallelism, search multiple areas simultaneously. |
|  -i, --image |                   Required. The image file to solve. |
| --sampling |                 (Default: 1) Use a preliminary search run with sampled quads. With sampling, we will not get all the potential quads from the database, we only get 1/<sampling> quads for which we run the first search round. This means less quads to compare to, which means less time spent in comparisons. If no solution is found with sampling, then all best candidate areas with any quads found will get searched without sampling. Finally if the best candidates give no solutions, we search the rest of the areas without sampling. In best case scenario, this can significantly shorten the blind solve times. In worst case scenario, it will extend it by a margin. Best reliably faster results are achieved with values 4..8.
|  --out-format |                  (Default: json) Output format. Valid values are 'json', 'tsv'. |
|  -o, --out |                      Output file. If not set, output will be printed to stdout. |
|  -x, --lower-density-offset |    (Default: 1) Include this many lower quad density passes in search (compared to image quad density).
|  -z, --higher-density-offset  |  (Default: 1) Include this many higher quad density passes in search (compared to image quad density).
|  --extended |                    (Default: false) Produce extended output. This will print out a lot of additional detail about the solve.
| --log-stdout |                  (Default: false) Verbose logging. If true, will log a lot of additional lines to stdout.
|  --log-file  |                   (Default: ) Verbose logging. Give a filename to print verbose log lines into a file.
| --use-config | Path to configuration file. By default tries to  load watney-solve-config.yml in the same directory where the solver is.

By setting `--south-first` and `--west-first` you can prioritize west and/or south over the default north/east first behavior.

# The output

The standard output (non-extended) as JSON looks like:
```JSON
{
  "success": true,
  "ra": 10.699383363408096,
  "dec": 41.233739193910566,
  "fieldRadius": 1.9419199703800536,
  "orientation": 118.30302117174008,
  "pixScale": 2.398400722425611
}
```
Where:
- success: true or false
- ra: the RA coordinate as decimal degrees
- dec: the Dec coordinate as decimal degrees
- fieldRadius: the field radius in degrees (imagine a circle drawn around the image's widest corners)
- orientation: the field orientation in degrees
- pixScale: pixel scale, in arc seconds per pixel

The TSV output is plain key-value strings, with key and value separated by a tab character ('\t'):
```
success true
ra      10.699383363408096
dec     41.233739193910566
fieldRadius     1.9419199703800536
orientation     118.30302117174008
pixScale        2.398400722425611
```

The extended output (`--extended` flag) gives out some more information:
```JSON
{
  "success": true,
  "ra": 10.699383363408094,
  "dec": 41.233739193910566,
  "fieldRadius": 1.9419199703800565,
  "orientation": 118.30302117174008,
  "pixScale": 2.3984007224256145,
  "timeSpent": "00:00:00.5028904",
  "searchIterations": 1,
  "searchRunCenter": "[10.25, 41.128055555555555]",
  "searchRunRadius": 2.0,
  "quadMatches": 108,
  "fieldWidth": 3.097934266466419,
  "fieldHeight": 2.3424380389023503,
  "fits_cd1_1": -0.0003157366622118217,
  "fits_cd1_2": 0.0005867266726920985,
  "fits_cd2_1": -0.0005864879715460347,
  "fits_cd2_2": -0.00031595967211472953,
  "fits_cdelt1": 0.0006660764075035569,
  "fits_cdelt2": 0.0006663923040155763,
  "fits_crota1": 118.30302117174008,
  "fits_crota2": 118.29586663465102,
  "fits_crpix1": 2325.0554679307497,
  "fits_crpix2": 1758.1229364862065,
  "fits_crval1": 10.699455989783395,
  "fits_crval2": 41.23366782000766
}
```
- timeSpent: time spent on the solve
- searchIterations: how many areas were searched
- searchRunCenter: the center coordinate of the search run that produced the result
- searchRunRadius: the field radius that was used in the above search run
- quadMatches: how many star quads matched
- fieldWidth: the width of the field, in degrees
- fieldHeight: the height of the field, in degrees
- fits_cd1_1 .. fits_cd2_2: for FITS, rotation and scale matrix
- fits_cdelt1..2: for FITS, coordinate increment along axis n
- fits_crota1..2: for FITS, coordinate system rotation angle
- fits_crpix1..2: for FITS, pixel coordinates of the reference point to which the projection and the rotation refer
- fits_crval1..2: for FITS, the center coordinate as right ascension and declination or longitude and latitude in decimal degrees

Additionally, the WCS file (an empty FITS file) that contains the WCS headers can be saved using the `--wcs <filename>` parameter.


# Performance considerations

The performance of the blind solve stems from the three main factors:
- How many searches needs to be performed
- How many quads need to be compared when finding matches
- How fast your CPU is

When you divide the sky sphere to search areas, the larger the areas, the less areas we have to search. So blind solves with large min-max radius are naturally faster. The tinier the field radius gets, the more searches we need to perform.

When finding matches, we have the option of picking the closest available quad density pass (compared to the image's quad density) from our quad database and trying to find matches from that - or to not limit ourselves to just one pass, and instead include one or more lower or higher density passes to potentially find more matches. While this will increase our chances of finding matches, at the same time it increases the number of quad comparisons we have to make, slowing down our search. So it's a tradeoff, perhaps with just one pass we may not find a solution, but with 2-3 passes we find it.

Finally, what kind of CPU we have available makes a big difference. A modern desktop PC with a good multi-core processor performs significantly better than an old PC or a SOC device like Raspberry Pi. The difference can be literally 1000% between a new PC and Pi4B for example.

# How it works

The technicality is described in more detail in [[BlindSearchStrategy]].
