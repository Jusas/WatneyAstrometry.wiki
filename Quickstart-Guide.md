# Installing watney-solve

First thing to do is to download the CLI app. Head over to the [Releases page and find the latest release](https://github.com/Jusas/WatneyAstrometry/releases), and from there pick your OS/architecture combination and download the package. Choose a directory for the app and extract the package there.

Next you will need a catalog star quad database to go with the app.
Currently (at the time of writing, for 0.9.0 initial pre-release) a single database has been built, which should cover fields with radius of at least 0.4 degrees (1440 arcsec). [The database is also downloadable from the Releases page](https://github.com/Jusas/WatneyAstrometry/releases/tag/0.9.0-qdb1). Download the database, and place it to any directory. The default configuration assumes that the database files are found under `./db` directory, i.e. in a subdirectory under the solver's directory but this can be changed by editing the configuration file `watney-solve-config.yml`.

Once you have the database and the configuration is correct, the solver is good to go.