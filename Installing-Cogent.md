Last Updated: 07/24/2018

* <a href="#conda">Installing Cogent using Anaconda</a>
* <a href="#gmap">Installing Minimap2 and Mash</a>
* <a href="#cupcake">Installing Cupcake (optional)</a>
* <a href="#test">Testing Cogent</a>


## Python Prerequisites

Cogent requires several Python libraries:

* Numpy
* Scipy
* Networkx
* [scikit-image](http://scikit-image.org/)
* Matplotlib
* Biopython
* bx-python ([pypi](https://pypi.python.org/pypi/bx-python/0.7.3), [conda](http://anaconda.org/cgat/bx-python))
* PuLP ([pypi](https://pypi.python.org/pypi/PuLP), [conda](http://conda.anaconda.org/timcera))
* [Complete-Striped-Smith-Waterman-Library](https://github.com/mengyao/Complete-Striped-Smith-Waterman-Library)


## External Software Requirement

(GMAP has been replaced by minimap2. No longer required!) 

* [Minimap2](https://github.com/lh3/minimap2), tested on v2.7-r654
* [Mash](https://github.com/marbl/Mash/releases), tested on v1.0.2


<a name="conda"/>

## Installing Cogent using Anaconda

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
git checkout tags/v3.3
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
run_mash.py Cogent 3.1
```


<a name="gmap"/>

## Installing Minimap2 and Mash

You need to install minimap2 and Mash following instructions below.

(1) Install [minimap2](https://github.com/lh3/minimap2). 

Once minimap2 is compiled, you can add it to `$PATH` variable.

To verify that you have minimap2 working, make sure that the following works at command line:
```
bash-4.1$ minimap2 --version
2.7-r654
```


(2) Install [Mash](https://github.com/marbl/Mash/releases). Here we download the pre-compiled binary and alias it.

```
cd <your_dir>
wget https://github.com/marbl/Mash/releases/download/v1.0.2/mash-Linux64-v1.0.2.tar.gz
tar zxvf mash-Linux64-v1.0.2.tar.gz
alias mash=`<your_dir>/mash`
```

You should add the `alias` line to your `.bashrc` or `.bash_profile` to avoid having to enter it every time you log in.

<a name="cupcake"/>

## Installing  Cupcake

In order to run family finding for a large dataset, you need to have [minimap2](https://github.com/lh3/minimap2) and [Cupcake](https://github.com/Magdoll/cDNA_Cupcake) installed. You should already have minimap2 installed since it is a pre-requisite.

To install Cupcake:

```
$ git clone https://github.com/Magdoll/cDNA_Cupcake.git
$ cd cDNA_Cupcake
$ git checkout -b tofu2 tofu2_v21
$ python setup.py build
$ python setup.py install
```



<a name="test"/>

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
process_kmer_to_graph.py -c test_human.weights test_human.fa \
   test_human.fa.s1000k30.dist test_human test_human
reconstruct_contig.py test_human/test_human_0
reconstruct_contig.py test_human/test_human_2
```

Details for what each scripts do are in [[Running Cogent]].