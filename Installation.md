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

(1) [Download](https://www.continuum.io/downloads) Anaconda latest version.
(2) Install Anaconda according to [tutorial](http://docs.continuum.io/anaconda/install#linux-install)
```
bash ~/Downloads/Anaconda3-2.4.0-Linux-x86_64.sh
export PATH=$HOME/anaconda2/bin:$PATH
```

For the `export` line, you may want to add them to `.bashrc` or `.bash_profile` in your home directory. Otherwise you will need to type it everytime you log in.


(3) Confirm conda is installed and update conda
```
conda -V
conda update conda
```

(4) Create a virtual environment ([tutorial](http://uoa-eresearch.github.io/eresearch-cookbook/recipe/2014/11/20/conda/)). I will call it `anaCogent`.
```
conda create -n anaCogent python=2.7 anaconda
source activate anaCogent
```

(5) Install additional libraries that we need
```
conda install -n anaCogent biopython
conda install -n anaCogent -c http://conda.anaconda.org/cgat bx-python
conda install -c http://conda.anaconda.org/timcera pulp
```

(5) Clone Cogent and install it
```
(anaCogent)-bash-4.1$ cd <your_dir>
(anaCogent)-bash-4.1$ git clone https://github.com/Magdoll/Cogent.git
(anaCogent)-bash-4.1$ cd Cogent
(anaCogent)-bash-4.1$ git submodule update --init --recursive
(anaCogent)-bash-4.1$ cd  Complete-Striped-Smith-Waterman-Library/src
(anaCogent)-bash-4.1$ make
(anaCogent)-bash-4.1$ export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:<your_dir>/Cogent/Complete-Striped-Smith-Waterman-Library/src
(anaCogent)-bash-4.1$ export PYTHONPATH=$PYTHONPATH:<your_dir>/Cogent/Complete-Striped-Smith-Waterman-Library/src
(anaCogent)-bash-4.1$ cd ../../
(anaCogent)-bash-4.1$ python setup.py build
(anaCogent)-bash-4.1$ python setup.py install
```

For the two lines of `export`, you may want to add them to `.bashrc` or `.bash_profile` in your home directory. Otherwise you will need to type it everytime you log in.

Now you should see that Cogent is installed by typing:
```
(anaCogent)-bash-4.1$ run_mash.py --version
run_mash.py Cogent 1.0
```
