Welcome to the JointSearch wiki!

Please note that JointSearch is currently under development and that the command-line interface might change.

JointSearch is a parallel tool that corrects a gene tree, with its sequences, a species tree, and a mapping between gene leaves and species leaves. It performs a tree search to find the  gene tree that maximizes the joint likelihood. We call joint likelihood the product between the phylogenetic likelihood (computed from the sequences) and the reconciliation likelihood (computed from the species tree). Our reconciliation model accounts for duplication, loss and (optional) transfer events.  

# Command-line interface

We strongly advise you to call JointSearch with `mpiexec` to parallelize the search. You should observe a significant speedup with up to `n / 2` processes, where `n` is the number of taxa in your gene tree. Do not allocate more processes than available on your hardware.

Simple example:
```
mpiexec -np 16 JointSearch -g gene.newick -s species.newick -a msa.fasta -m map.link -p myresult/run1
```

|    Command                |  Meaning  |
|---------------------------|-----------|
| `-g`, `--gene-tree`     | Initial gene tree file (newick). |
| `-s`, `--species-tree`     | Species tree file (newick). |
| `-a`, `--alignment`     | MSA file (fasta, phylip or phylip interleaved). |
| `-m`, `--map`     | Gene-to-species mapping file. For now, we only support one format, with one line per species(`species1:gene1;gene2;...`)|
| `--strategy {EVAL, SPR}`     | Search mode: `EVAL` just evaluates the likelihood and the rates. `SPR` also starts a tree search with SPR moves. Default is `SPR` |
| `-r`, `--reconciliation-model {UndatedDL, UndatedDTL, DatedDL}`     | The probabilistic model used to compute the reconciliation likelihood. Default is UndatedDL |
| `--libpll-model`     | The probabilistic model used to compute the phylogenetic likelihood. See [RAxML-NG documentation](https://github.com/amkozlov/raxml-ng/wiki/Input-data#single-model). Default is `GTR`.|
| `-p`, `--prefix`     | Output files prefix |
| `--dupRate`     | User-defined duplication rate (you need to define lossRate as well). If not given, will be inferred. |
| `--lossRate`     | User-defined loss rate (you need to define dupRate as well). If not given, will be inferred.  
| `--transferRate`     | User-defined transfer rate  (you need to define dupRate and lossRate as well). If not given, will be set to 0 if the other rates are given, or it will be inferred.  |

