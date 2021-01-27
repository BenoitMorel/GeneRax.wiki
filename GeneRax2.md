## WARNING:


 **This page documents GeneRax2 which is not yet released!!**



If this page does not help you, please write to us on our google group:  https://groups.google.com/g/generaxusers

# Overview

GeneRax is a parallel tool for maximum likelihood based gene tree inference under gene duplication, transfer, and loss.
It infers reconciled gene trees from:
* a rooted bifurcating species tree
* (per-family) multiple sequence alignments
* the mapping between gene taxa and species taxa

Since the version 2.0.0, GeneRax can also infer rooted species tree (or root an existing species tree) from a set of unrooted gene trees with our method named SpeciesRax.  

# The GeneRax pipeline

This section describes all the steps implemented in our pipeline. Note that all the steps are optional. Which steps to run depends on your input data (MSAs, gene trees and/or species trees) and on the results you are interested in (reconciled gene trees and/or rooted species tree). 
* gene tree inference from the MSAs
* rooted species tree inference from the gene trees (gene trees) or just species tree rooting
* gene tree correction
* species tree branch support (from the gene trees with speciation-driven quartet score)
* gene tree / species tree reconciliation
* species tree branch lengths estimation


# Command-line interface

To use parallelization, please call GeneRax with `mpiexec`.  (`mpiexec -np NUMBER_OF_CORES build/bin/generax [arguments]`)

General commands:

|    Command                |  Comment  |
|---------------------------|-----------|
| `-h`, `--help`  | Print the help message |
| `-f`, `--families`     | Per-family inputs ([syntax](https://github.com/BenoitMorel/GeneRax/wiki/GeneRax#families-file)) |
| `-s`, `--species-tree`     | Species tree file (newick). The species tree must be rooted and bifurcating.|
| `-r`, `--rec-model {UndatedDL, UndatedDTL}`     | The probabilistic model used to compute the reconciliation likelihood. UndatedDL accounts for duplication and losses. UndatedDTL also accounts for horizontal gene transfers. Default is UndatedDTL. |
| `-p`, `--prefix`     | Output directory. This directory will be created.|
| `--seed`  | Random seed. Default is 123. |
| `--skip-family-filtering` | Skip all safety checks performed before running GeneRax, such as checking that gene-species mappings are well defined.   |

Gene tree correction commands:

|    Command                |  Comment  |
|---------------------------|-----------|
| `--strategy {EVAL, SPR}`     | Search mode: `EVAL` does not optimize the tree topology, and just evaluates the likelihood, the DTL rates and the reconciliation of the starting gene trees. `SPR` performs a tree search (with SPR moves). Default is `SPR`. |
| `--max-spr-radius`     | The maximum radius used for SPR moves in the tree search. Increasing this number makes the search more exhaustive, but also slower. Default (and recommended) value is 5.  |

Species tree inference commands:

|    Command                |  Comment  |
|---------------------------|-----------|
| `hey`  | HEY |
| `hey`  | HEY |
| `hey`  | HEY |
| `hey`  | HEY |

# Families file

* The families file allows you to specify per-family parameters.
* In a families file, everything after a `#` will be ignored. 
* The file should start with the tag `[FAMILIES]`.
* A family block starts with `-` and the family name. A family block contains:
  * the path to the sequence alignment (mandatory)
  * the sequence substitution model (mandatory, see this [section](https://github.com/BenoitMorel/GeneRax/wiki/GeneRax#substitution-model))
  * the path to the starting gene tree (optional, see this [section](https://github.com/BenoitMorel/GeneRax/wiki/GeneRax#starting-gene-tree)) 
  * the path to the gene to species mapping file (optional, see this [page](https://github.com/BenoitMorel/GeneRax/wiki/Gene-to-species-mapping))


Please note that a valid family should contain at least three sequences. Also, GeneRax only supports taxon names that [raxml-ng](https://github.com/amkozlov/raxml-ng/) supports: in particular, taxon labels with spaces, tabs, newlines, commas, colons, semicolons and parenthesis are invalid.

When no gene-to-species mapping file is given, GeneRax infers the mappings from the taxa names (see [this page](https://github.com/BenoitMorel/GeneRax/wiki/Gene-to-species-mapping) (optional)).

Example:
```
[FAMILIES] # this is a comment
- family_1
starting_gene_tree = raxml_tree_1.newick
alignment = alignment_1.fasta
mapping = mapping_file_1.link
subst_model = GTR+G
- family_2 
alignment = alignment_2.fasta
subst_model = GTR+G
- family_3
starting_gene_tree = raxml_tree_3.newick
alignment = alignment_3.fasta
mapping = mapping_file_3.link
subst_model = GTR+G

```

We provide a short [python script](https://github.com/BenoitMorel/GeneRax/blob/master/scripts/build_families_file.py) to generate a families file from a set of directories containing the alignments, the starting trees (optional) and the mapping files (optional).




# Starting gene tree

For each family, a starting gene tree can be given. If no starting gene tree is given, GeneRax generates a random starting gene tree. When starting from a random tree, GeneRax adds an additional step to optimize the gene tree based on the sequences only. 


# Substitution model

The substitution model describes under which model sequences evolved.

You can give as input the substitution model name (GTR, DAYHOFF etc.). Alternatively, you can give a file containing the model string. We use the same syntax as [RAxML-NG](https://github.com/amkozlov/raxml-ng). In particular, if you inferred gene trees with RAxML-NG, you can use the `.best.model` file as substitution model.

Recommendation: we observed (on simulations) that the gene tree quality increases significantly when using a substitution model with several gamma rate categories (`GTR+G`, `LG+G` instead of `GTR` or `LG`). We strongly encourage users to add `+G` to their substitution model.

# Outputs

For a given family `fam_xxx`, GeneRax outputs:
* `results/fam_xxx/geneTree.newick`: the inferred gene tree with branch lengths (in terms of expected substitutions per unit of time)
* `results/fam_xxx/stats.txt`: a  file with the phylogenetic and the 
reconciliation log-likelihoods in the first line, and the duplication, loss and transfer (in this order!) rates in the second line.
* `reconciliations/fam_xxx_eventCounts.txt`: a file with the number of inferred gene events (speciation, speciation+loss, duplication, transfer, transfer+loss, loss only (should be 0), terminal node). 
* `reconciliations/fam_xxx_reconciliated.nhx`: the inferred gene tree reconciled with the species tree, in NHX format (can be opened for visualization with Notung).
* `reconciliations/fam_xxx_reconciliated.xml`: the inferred gene tree reconciled with the species tree, in RecPhyloxml format (can be opened for online visualization with [recphylovisu](http://phylariane.univ-lyon1.fr/recphyloxml/recphylovisu)).
* `reconciliations/fam_xxx_speciesEventCounts.txt`: number of events per species, in the following order: speciations (including leaves), duplications, losses, transfers. Note that a speciation-loss event will be counted as one speciation and one loss (same applies to transfer-loss).
* `reconciliations/fam_xxx_transfers.txt`: mainly for internal use. Contains, for each inferred transfer, the giving and the receiving species.
 * `reconciliations/fam_xxx_orthogroups.txt`: please ignore this file, the corresponding feature is still under development.

# Viewing results

We recommend two viewers to visualize GeneRax reconciled trees:
* [RecPhyloVisu](http://phylariane.univ-lyon1.fr/recphyloxml/recphylovisu), using the RecPhyloXML format (`.xml` files). When the website does not work, an alternative downloadable version can be found [here](https://www.jsdelivr.com/package/npm/recphyloxml-visu-reconciliation). Be aware that the viewer adds an unnecessary loss after each HGT. 
* [Notung](http://www.cs.cmu.edu/~durand/Notung/), with the NHX format (`.nhx`files). 

Please let me know if you know any better viewer for reconciled gene trees!

