Welcome to the JointSearch wiki!

Please note that JointSearch is currently under development and that the command-line interface might change.

JointSearch is a parallel tool that corrects a gene tree, with its sequences, a species tree, and a mapping between gene leaves and species leaves. It performs a tree search to find the  gene tree that maximizes the joint likelihood. We call joint likelihood the product between the phylogenetic likelihood (computed from the sequences) and the reconciliation likelihood (computed from the species tree). Our reconciliation model accounts for duplication, loss and (optional) transfer events.  

# Command-line interface


|    Command                |  Meaning  |
|---------------------------|-----------|
| `-g`, `--gene-tree`     | Input gene tree file (newick). |
| `-s`, `--species-tree`     | Input species tree file (newick). |
| `-a`, `--alignment`     | Input MSA file (fasta, phylip or phylip interleaved). |
| `--strategy {EVAL, SPR}`     | Search mode: `EVAL` just evaluates the likelihood and the rates. `SPR` also starts a tree search with SPR moves. Default is `SPR` |
| `--reconciliation-model {UndatedDL, UndatedDTL, DatedDL}`     | The probabilistic model used to compute the reconciliation likelihood. Default is UndatedDL |
| `--libpll-model`     | The probabilistic model used to compute the phylogenetic likelihood. See [RAxML-NG documentation](https://github.com/amkozlov/raxml-ng/wiki/Input-data#single-model). Default is `GTR` (DNA input).|
| `-t`, `--threads`     | threads / cores number |
| `-p`, `--prefix`     | Output files prefix |
| `--rooted-gene-tree`     | Compute the likelihood on a rooted tree (should be faster) |
| `--no-felsenstein-likelihood`     | Only use the reconciliation score |

