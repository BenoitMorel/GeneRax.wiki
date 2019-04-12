_GeneRax is currently under development. The syntax may change and the wiki might sometimes not be up-to-date._


GeneRax is a parallel C++ tool that corrects or infers a set of gene trees from their sequences, an undated species tree and a mapping between gene leaves and species leaves. 
It performs tree searches to find the set of gene trees that maximizes their joint likelihood. We call joint likelihood the product between the phylogenetic likelihood (computed from the sequences, as in RAxML) and the reconciliation likelihood (computed from the species tree). Our probabilistic reconciliation model accounts for duplication, loss and (optional) transfer events.

# Command-line interface

GeneRax needs to be called with `mpiexec` with at least 2 cores. (`mpiexec -np NUMBER_OF_CORES [...]`)


|    Command                |  Comment  |
|---------------------------|-----------|
| `-f`, `--families`     | Per-family inputs ([syntax](https://github.com/BenoitMorel/GeneRax/wiki/GeneRax#families-file)) |
| `-s`, `--species-tree`     | Species tree file (newick). |
| `--strategy {EVAL, SPR}`     | Search mode: `EVAL` just evaluates the likelihood and the rates. `SPR` also starts a tree search with SPR moves. Default is `SPR` |
| `-r`, `--reconciliation-model {UndatedDL, UndatedDTL}`     | The probabilistic model used to compute the reconciliation likelihood. Default is UndatedDL |
| `-p`, `--prefix`     | Output files prefix |
| `--dupRate`     | User-defined duplication rate (you need to define lossRate as well). If not given, will be inferred. |
| `--lossRate`     | User-defined loss rate (you need to define dupRate as well). If not given, will be inferred.  
| `--transferRate`     | User-defined transfer rate  (you need to define dupRate and lossRate as well). If not given, will be set to 0 if the other rates are given, or it will be inferred.  |

# Families file

* The families file allows you to specify per-family parameters.
* In a families file, everything after a `#` will be ignored. 
* The file should start with the tag `[FAMILIES]`.
* A family block starts with `-` and the family name. A family block contains:
  * the path to the sequence alignment (mandatory)
  * the sequence substitution model (mandatory, see this [section](https://github.com/BenoitMorel/GeneRax/wiki/GeneRax#substitution-model))
  * the path to the starting gene tree (optional, see this section) 
  * the path to the gene to species mapping file (optional, see this [page](https://github.com/BenoitMorel/GeneRax/wiki/Gene-to-species-mapping))

If you do not specify a gene to species mapping file, the mappings will be inferred from the taxa names (see [this page](https://github.com/BenoitMorel/GeneRax/wiki/Gene-to-species-mapping) (optional)).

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

# Starting gene tree



# Substitution model



 