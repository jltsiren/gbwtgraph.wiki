## Documentation

* Data model
* File formats
* GBWTGraph
* Construction from GFA
* Minimizer index
* [[Version history|Version History]]

## Public interface

Everything is in namespace `gbwtgraph`. Use linker option `-lgbwtgraph` to link against the GBWTGraph library.

* [gfa.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/gfa.h): Construction from GFA
  * Includes [utils.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/utils.h)
* [gbwtgraph.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/gbwtgraph.h): GBWTGraph interface
  * Includes [utils.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/utils.h)
* [minimizer.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/minimizer.h): Minimizer index interface
  * Includes [utils.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/utils.h)
* [utils.h](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/utils.h): Utilities and definitions
