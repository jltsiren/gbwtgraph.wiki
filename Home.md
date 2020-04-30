## Documentation

* Data model
* File formats
* GBWTGraph
* Construction from GFA
* Minimizer index
* [[Version history|Version History]]

## Public interface

Everything is in namespace `gbwtgraph`. Use linker option `-lgbwtgraph` to link against the GBWTGraph library.

### Main interface

* [gbwtgraph.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/gbwtgraph.h): GBWTGraph interface
  * Includes [utils.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/utils.h)
* [minimizer.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/minimizer.h): Minimizer index interface
  * Includes [utils.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/utils.h)

### Construction

* [gfa.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/gfa.h): GBWTGraph construction from GFA
  * Includes [utils.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/utils.h)
* [index.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/index.h): Minimizer index construction from GBWTGraph
  * Includes [gbwtgraph.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/gbwtgraph.h)
  * Includes [minimizer.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/minimizer.h)
* [path_cover.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/path_cover.h): GBWT construction from a greedy path cover of a graph
  * Includes [gbwtgraph.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/gbwtgraph.h)

### Utilities

* [algorithms.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/algorithms.h): Graph algorithms
  * Includes [gbwtgraph.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/gbwtgraph.h)
* [cached_gbwtgraph.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/cached_gbwtgraph.h): Cached GBWTGraph interface
  * Includes [gbwtgraph.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/gbwtgraph.h)
* [utils.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/utils.h): Utilities and definitions
