Last Updated: 1/29/2016


## Python Prerequisites

Cogent requires several Python libraries:

* Numpy
* Scipy
* Networkx
* [scikit-image](http://scikit-image.org/)
* Biopython
* bx-python ([pypi](https://pypi.python.org/pypi/bx-python/0.7.3), [conda](http://anaconda.org/cgat/bx-python))
* PuLP ([pypi](https://pypi.python.org/pypi/PuLP), [conda](http://conda.anaconda.org/timcera))
* [Complete-Striped-Smith-Waterman-Library](https://github.com/mengyao/Complete-Striped-Smith-Waterman-Library)

Instead of trying to install all of these packages on your own, I *highly recommend* that you use a package manager like [Anaconda](http://docs.continuum.io/anaconda/install) and create a virtualenv to host the dependencies and Cogent itself. The installation tutorial below will walk you through the steps.


## External Software Requirement

* [GMAP](http://research-pub.gene.com/gmap/)
* [Mash](https://github.com/marbl/Mash/releases), tested on v1.0.2


## Installation

We will first install Anaconda and create a virtualenv under it.

1. [Download](https://www.continuum.io/downloads) Anaconda latest version.
2. Install Anaconda according to [tutorial](http://docs.continuum.io/anaconda/install#linux-install)

```
export PATH=$HOME/anaconda2/bin:$PATH
http://conda.pydata.org/docs/_downloads/conda-cheatsheet.pdf
-- create venv underAnaconda
http://uoa-eresearch.github.io/eresearch-cookbook/recipe/2014/11/20/conda/
conda create -n anaCogent python=2.7 anaconda
source activate anaCogent
-- install packages not in anaCogent
conda install -n anaCogent biopython
conda install -n anaCogent -c http://conda.anaconda.org/cgat bx-python
conda install -c http://conda.anaconda.org/timcera pulp
```

