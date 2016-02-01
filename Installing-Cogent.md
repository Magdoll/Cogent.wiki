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

Instead of trying to install all of these packages on your own, I **highly recommend** that you use a package manager like [Anaconda](http://docs.continuum.io/anaconda/install) and create a virtualenv to host the dependencies and Cogent itself. The installation tutorial below will walk you through the steps.


## External Software Requirement

* [GMAP](http://research-pub.gene.com/gmap/)
* [Mash](https://github.com/marbl/Mash/releases), tested on v1.0.2


## Installing Cogent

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

(4) Create a virtual environment ([tutorial](http://uoa-eresearch.github.io/eresearch-cookbook/recipe/2014/11/20/conda/)). I will call it `anaCogent`. Type `y` to agree to the interactive questions.
```
conda create -n anaCogent python=2.7 anaconda
source activate anaCogent
```

Once you have activated the virtualenv, you should see your prompt changing to something like this:

```
(anaCogent)-bash-4.1$
```

(5) Install additional libraries that we need
```
conda install -n anaCogent biopython
conda install -n anaCogent -c http://conda.anaconda.org/cgat bx-python
conda install -c http://conda.anaconda.org/timcera pulp
```

(5) Clone Cogent and install it
```
cd <your_dir>
git clone https://github.com/Magdoll/Cogent.git
cd Cogent
git submodule update --init --recursive
cd  Complete-Striped-Smith-Waterman-Library/src
make
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:<your_dir>/Cogent/Complete-Striped-Smith-Waterman-Library/src
export PYTHONPATH=$PYTHONPATH:<your_dir>/Cogent/Complete-Striped-Smith-Waterman-Library/src
cd ../../
python setup.py build
python setup.py install
```

For the two lines of `export`, you may want to add them to `.bashrc` or `.bash_profile` in your home directory. Otherwise you will need to type it everytime you log in.

Now you should see that Cogent is installed by typing:
```
(anaCogent)-bash-4.1$ run_mash.py --version
run_mash.py Cogent 1.0
```


## Installing GMAP and Mash

(1) Install [GMAP](http://research-pub.gene.com/gmap/). If you already have GMAP, you can skip this step.

```
wget http://research-pub.gene.com/gmap/src/gmap-gsnap-2015-12-31.v6.tar.gz
tar zxvf gmap-gsnap-2015-12-31.v6.tar.gz
cd gmap-2015-12-31
./configure --prefix=$HOME
make
make install
```

(2) Install [Mash](https://github.com/marbl/Mash/releases). Here we download the pre-compiled binary and alias it.

```
cd <your_dir>
wget https://github.com/marbl/Mash/releases/download/v1.0.2/mash-Linux64-v1.0.2.tar.gz
tar zxvf mash-Linux64-v1.0.2.tar.gz
alias mash=`<your_dir>/mash`
```

You should add the `alias` line to your `.bashrc` or `.bash_profile` to avoid having to enter it every time you log in.


## Testing Cogent

Cogent includes a small example for testing. You can run it multiple ways.

Via unittest:
```
cd <cogent_directory>
python setup.py test
```

Directly running the test script:
```
python <cogent_directory>/Cogent/test/test_cogent.py
```

Or, running it as you would on a real sample, by executing several independent scripts:
```
cd <cogent_directory>/test_data
run_mash.py test_human.fa 
process_kmer_to_graph.py -c test_human.weights test_human.fa test_human.fa.k30.dist test_human
reconstruct_contig.py test_human/0
reconstruct_contig.py test_human/2
```

Details for what each scripts do are in [[Running Cogent]].

