This document is intended to be an informal record of decisions and ideas for integrating QIIME 2 and Galaxy.

Expect tpyos and, poor grammer. Neither should what is documented here be considered prescriptive.

## Project Plan:

 1. Build a testing plugin inside of q2galaxy
    1. Improve [SDK-controlled plugin registration](https://github.com/qiime2/qiime2/pull/431)
 1. Register examples which can be tested via Galaxy
    1. Make .qz[av] files testable in Galaxy
    1. [Extend plugin API to admit usage examples](https://github.com/qiime2/q2galaxy/wiki/Plugin-API-for-Usage)
 1. Handle tabular data <-> qiime2.Metadata conversion
 1. Write actions which use various combinations of plugin-registrable input
    1. Pay particular attention to odd combinations such as optional booleans, etc
 1. Handle import/export tools
    1. How does this work with dataset collections?
 1. Handle "Semantic Properties" and `TypeMap` constructs
 1. Set conda requirements correctly
    1. Constrain versions sufficiently to handle dependency updates without breaking new installations (e.g. new Pandas version is released after tool release, this invariably breaks *something* unexpectedly)
    1. Get QIIME 2 recipes on bioconda
 7. Handle tool publication/distribution

 7. Can Galaxy workflow composition be constrained by `<filter>`?
 

