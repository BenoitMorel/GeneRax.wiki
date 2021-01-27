# Warning

**This page documents GeneRax2 which is not released yet**

# Usage

SpeciesRax is implemented within GeneRax. See the GeneRax documentation for an overview of the pipeline and for a detailed list of command-line arguments.

# Recommendations

Here we list several recommendations for running species tree inference with SpeciesRax. Those recommendations are irrelevant for gene tree correction. Most of these points are discussed in the paper describing SpeciesRax. 

* Use the UndatedDTL model instead of the UndatedDL model, even if you do not expect any horizontal gene transfer. We observed that the UndatedDL model performed poorly on both simulations and empirical datasets. We think that it is due to the fact that gene trees are often too inaccurate: UndatedDL needs too many DL events to "explain" such errors and this adds a lot of noise in the overall likelihood score.

* Enable the --prune-species-tree mode. This mode was introduced to leverage the negative impact of missing data or inaccurate gene family clustering: in this mode, the placement of species that are not covered by a family does not affect the likelihood of this family. We observed (on empirical datasets) more consistent results and inferred species tree roots more accurately with this mode. 

* Do not rely on a species tree inferred from a single gene family. If you are interested in a particular gene family, we encourage you to get more data (more gene families) to build the species tree or to use a species tree from the literature. We cannot provide a rule of thumb for the minimum number of gene families, but the more, the better :-)

# Branch support values interpretation

TODO

* 