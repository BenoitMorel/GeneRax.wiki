_GeneRax is currently under development. The syntax may change and the wiki might sometimes not be up-to-date. _


GeneRax is a parallel C++ tool that corrects or infers a set of gene trees from their sequences, an undated species tree and a mapping between gene leaves and species leaves. 
It performs tree searches to find the set of gene trees that maximizes their joint likelihood. We call joint likelihood the product between the phylogenetic likelihood (computed from the sequences, as in RAxML) and the reconciliation likelihood (computed from the species tree). Our probabilistic reconciliation model accounts for duplication, loss and (optional) transfer events.

# Command-line interface

To use parallelization, please call GeneRax with `mpiexec`.  (`mpiexec -np NUMBER_OF_CORES build/bin/generax [arguments]`)


|    Command                |  Comment  |
|---------------------------|-----------|
| `-f`, `--families`     | Per-family inputs ([syntax](https://github.com/BenoitMorel/GeneRax/wiki/GeneRax#families-file)) |
| `-s`, `--species-tree`     | Species tree file (newick). |
| `--strategy {EVAL, SPR}`     | Search mode: `EVAL` just evaluates the likelihood and the rates. `SPR` also starts a tree search with SPR moves. Default is `SPR`. |
| `-r`, `--rec-model {UndatedDL, UndatedDTL}`     | The probabilistic model used to compute the reconciliation likelihood. UndatedDL accounts for duplication and losses. UndatedDTL also accounts for horizontal gene transfers. Default is UndatedDL. |
| `-p`, `--prefix`     | Output prefix. |
| `--dup-rate`     | User-defined duplication rate (you need to define lossRate as well). If not given, will be inferred. |
| `--loss-rate`     | User-defined loss rate (you need to define dupRate as well). If not given, will be inferred.  
| `--transfer-rate`     | User-defined transfer rate  (you need to define dupRate and lossRate as well). If not given and if the duplication and loss rates are given, the transfer rate is set to 0. If no rate is given, will be inferred.  |
| `--max-spr-radius`     | The maximum radius used for SPR moves in the tree search. Increasing this number makes the search more exhaustive, but also slower. Default is 5.  |

# Families file

* The families file allows you to specify per-family parameters.
* In a families file, everything after a `#` will be ignored. 
* The file should start with the tag `[FAMILIES]`.
* A family block starts with `-` and the family name. A family block contains:
  * the path to the sequence alignment (mandatory)
  * the sequence substitution model (mandatory, see this [section](https://github.com/BenoitMorel/GeneRax/wiki/GeneRax#substitution-model))
  * the path to the starting gene tree (optional, see this [section](https://github.com/BenoitMorel/GeneRax/wiki/GeneRax#starting-gene-tree)) 
  * the path to the gene to species mapping file (optional, see this [page](https://github.com/BenoitMorel/GeneRax/wiki/Gene-to-species-mapping))

When no gene-to-species mapping file is given, GeneRax infers the mappings from the taxa names (see [this page](https://github.com/BenoitMorel/GeneRax/wiki/Gene-to-species-mapping) (optional)).

Example:
```
[FAMILIES] # this is a comment
- family_1
starting_gene_tree = raxml_tree_1.newick
alignment = alignment_1.fasta
mapping = mapping_file_1.link
subst_model = GTR
- family_2 
alignment = alignment_2.fasta
subst_model = GTR
- family_3
starting_gene_tree = raxml_tree_3.newick
alignment = alignment_3.fasta
mapping = mapping_file_3.link
subst_model = GTR

```

We provide a short [python script](https://github.com/BenoitMorel/GeneRax/blob/master/scripts/build_families_file.py) to generate a families file from a set of directories containing the alignments, the starting trees (optional) and the mapping files (optional).


# Starting gene tree

For each family, a starting gene tree can be given. If no starting gene tree is given, GeneRax generates a random starting gene tree. When starting from a random tree, GeneRax adds an additional step to optimize the gene tree based on the sequences only. 

As a rough estimation, starting from a random tree makes the whole search twice slower.


# Substitution model

The substitution model describes under which model sequences evolved.

You can give as input the substitution model name (GTR, DAYHOFF etc.). Alternatively, you can give a file containing the model string. We use the same syntax as [RAxML-NG](https://github.com/amkozlov/raxml-ng). In particular, if you inferred gene trees with RAxML-NG, you can use the `.best.model` file as substitution model.

 