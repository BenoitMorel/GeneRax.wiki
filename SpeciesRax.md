


**SpeciesRax** is a feature of **GeneRax**. It is not a separate executable. See the GeneRax documentation for an overview of the pipeline and for a detailed list of command-line arguments. 

# Recommendations

Here we list several recommendations for running rooted species tree inference with SpeciesRax. Those recommendations are irrelevant for gene tree correction. Most of these points are discussed in our [preprint](https://www.biorxiv.org/content/10.1101/2021.03.29.437460v1). 

* Use the UndatedDTL model instead of the UndatedDL model, even if you do not expect any horizontal gene transfer. We observed that the UndatedDL model performed poorly on both simulations and empirical datasets. We think that it is due to the fact that gene trees are often inaccurate: UndatedDL needs too many DL events to "explain" such errors and this adds a lot of noise in the overall likelihood score.

* Enable the --prune-species-tree mode, unless you do not expect missing data. This mode was introduced to leverage the negative impact of missing data or inaccurate gene family clustering. We observed more consistent results and inferred more plausible trees with this mode in our empirical experiments. See the SpeciesRax manuscript for more information.

* Do not rely on a species tree inferred from a very small number of single gene families. If you are interested in a particular gene family, we encourage you to get more data (more gene families) to build the species tree or to use a species tree from the literature. We cannot provide a rule of thumb for the minimum number of gene families, but the more, the better!

# Paralogy-aware quartet uncertainty score interpretation

SpeciesRax computes the [EQPIC score](https://cdn.vanderbilt.edu/vu-wp0/wp-content/uploads/sites/191/2020/02/14194716/2020_Zhou_etal_SystBiol.pdf) from [paralogy-aware quartets](https://academic.oup.com/mbe/article/37/11/3292/5850411). 

This score does not behave like bootstrap support values:
* it ranges from -1 to 1 (the largest, the better)
* its limit when the size of the data is infinite is not expected to be -1 nor 1. The EQPIC score measures the incongruence with the gene trees. A score equal to one mean that there is absolutely no incongruence (perfect gene tree reconstruction, perfect handling of paralogy and no ILS for instance) around this branch. Incongruence is not expected to decrease when the quantity of gene families increases.

Note that these value are **NOT** informative about the confidence in the root position, because the quartets are unrooted!!!

We provide the following rule of thumb for interpreting values, but this rule should be taken with extreme caution:
* 1: perfect support 
* \> 0.5: excellent support
* \> 0.2: very good support
* \> 0.0: positive support
* < 0.0: negative support (one alternative quartet is more represented)



