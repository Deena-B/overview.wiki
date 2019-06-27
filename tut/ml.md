
# Determine cell lineage relationships w/ machine learning

## Aim: use machine learning to create a dendogram that shows mitochondria sequence similarity between cells

## Data

Input: 1 fasta file per cell 

## Methods

Calculate a sequence similarity matrix
- how?

Perform heirarchical clustering
- scikitlearn dendogram (or R h-clust)
  - principal component analysis?
    - See Serge's: [phylogenetic tree and distributed genome represenation.ipynb](https://github.com/sergeman/fastai-genomic/blob/master/ipynb/phylogenetic%20tree%20and%20distributed%20genome%20represenation.ipynb)

Generate a cluster heatmap
- seaborn (See Serge's ipynb, link above)

Google these terms or read these pages to find out more about methods we should consider
- boosted decision tree
- Markov chain Monte Carlo (MCMC)
  - [How would you explain Markov Chain Monte Carlo (MCMC) to a layperson?](https://stats.stackexchange.com/questions/165/how-would-you-explain-markov-chain-monte-carlo-mcmc-to-a-layperson?fbclid=iwar0wo2ykhegvokymvm3tlrwx0smn9emocnvuxmbtx5wo4hwsfgovude5rsa&newreg=cb0d0ce9590f4a34bf24d350e5bbeb60)
- [Bayesian Evolutionary Analysis with BEAST (Book)](https://b-ok.cc/book/2927500/e2c369?fbclid=IwAR2mNKwqbhsWZhrzMk8yhc_kee253445lkvGgW1GS5uLfITUo1PxPkYsUpo)
- hamming distance
- Andrew Rambaut
  - http://tree.bio.ed.ac.uk/
  - http://tree.bio.ed.ac.uk/software/beast/
- Beast
  - https://beast.community/
- Beast2
  - https://www.beast2.org/
  - https://www.beast2.org/glossary/

Download Practice Fasta Files
- Flu genes are short and there are tons of them. For an example on how to download ~100 fasta files that are ~1,500 nucleotides (nt) long, see our tutorial "[dwnld flu fa](https://github.com/deepcelllineage/overview/wiki/dwnld-flu-fa)"








