_GeneRax is currently under development. The syntax may change and the wiki might sometimes not be up-to-date._


GeneRax is a parallel C++ tool aims to correct or infer a set of gene trees from their sequences, an undated species tree and a mapping between gene leaves and species leaves. 
It performs tree searches to find the set of gene trees that maximizes their joint likelihood. We call joint likelihood the product between the phylogenetic likelihood (computed from the sequences, as in RAxML) and the reconciliation likelihood (computed from the species tree). Our probabilistic reconciliation model accounts for duplication, loss and (optional) transfer events.

# Command-line interface

GeneRax needs to be called with `mpiexec` with at least 2 cores. (`mpiexec -np NUMBER_OF_CORES [...]`)


|    Command                |  Comment  |
|---------------------------|-----------|
| `-f`, `--families`     | Per-family inputs. |
| `-s`, `--species-tree`     | Species tree file (newick). |
| `--strategy {EVAL, SPR}`     | Search mode: `EVAL` just evaluates the likelihood and the rates. `SPR` also starts a tree search with SPR moves. Default is `SPR` |
| `-r`, `--reconciliation-model {UndatedDL, UndatedDTL}`     | The probabilistic model used to compute the reconciliation likelihood. Default is UndatedDL |
| `-p`, `--prefix`     | Output files prefix |
| `--dupRate`     | User-defined duplication rate (you need to define lossRate as well). If not given, will be inferred. |
| `--lossRate`     | User-defined loss rate (you need to define dupRate as well). If not given, will be inferred.  
| `--transferRate`     | User-defined transfer rate  (you need to define dupRate and lossRate as well). If not given, will be set to 0 if the other rates are given, or it will be inferred.  |

# Families file

TODO

 