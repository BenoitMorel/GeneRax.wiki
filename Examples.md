THIS PAGE IS UNDER CONSTRUCTION (I still need to comment the examples)

The GeneRax repository contains several examples that illustrate different use cases.
This page describes the examples provided in the GeneRax repository. Each example runs different parts of the pipeline and corresponds to a specific use case.

To run the examples, you need to get GeneRax from github, compile it, and run the [examples](https://github.com/BenoitMorel/GeneRax/tree/master/examples) from the root directory of the repository.

## Gene tree correction and reconciliation

Run with:
`./examples/gene_tree_correction/run_plants.sh`

## Species tree inference with SpeciesRax

Run with:
`./examples/species_tree_inference/run_speciesrax.sh`

## Comparing two (or more) candidate species trees 

### With the alignments

Run with:
`./examples/compare_two_species_trees/compare_joint_likelihood.sh`

### Without the alignments

Run with:
`./examples/compare_two_species_trees/compare_speciesrax.sh`
