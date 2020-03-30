## Current version

* Implemented the new `SerializableHandleGraph` interface.
* Query `MinimizerIndex::count_and_find()` that returns the occurrence count and a pointer to the internal representation of the occurrences.
* Better path cover for acyclic component by always starting from a head node.
* Avoid querying for nonexistent nodes during construction when the source graph has gaps between node ids.

## Releases

### v0.2 (2019-11-08)

* An option to use 128-bit keys in the minimizer index, supporting up to 63 bp minimizers.
* GBWT construction from a greedy path cover of an arbitrary graph.
* GBWT construction by sampling local haplotypes by their true frequencies.

### v0.1 (2019-09-06)

* The first standalone release of GBWTGraph. 
* `handlegraph::HandleGraph` and `handlegraph::SerializableHandleGraph` interfaces.
* A version of `follow_edges()` that only follows paths supported by the haplotypes.
* Direct access to the internal sequence representation.
* Graph construction from GFA 1.0 with no overlaps/containments and integer segment identifiers.
* Minimizer index construction from the haplotypes.
* Requires GBWT v1.0.

## Future work

### General

* Merging graphs (over the same chromosome / multiple chromosomes).

### GFA

* Mapping arbitrary segment names to node identifiers.
* Parsing path names and storing them in GBWT metadata.
* GBWT construction parameters in `gfa2gbwt`.
