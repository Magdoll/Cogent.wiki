Last Updated: 03/09/2018

* <a href="#conda">option 1: Installing Cogent using Anaconda</a>
* <a href="#pf">option 2: Installing Cogent using Pitchfork</a>
* <a href="#gmap">Installing Minimap2 and Mash</a>
* <a href="#cupcake">Installing Cupcake (optional)</a>
* <a href="#test">Testinggi Cogent</a>

Instead of trying to install all of the Python packages on your own, I **highly recommend** that you use a package manager like [Anaconda](http://docs.continuum.io/anaconda/install) or use PacBio's [Pitchfork](https://github.com/PacificBiosciences/pitchfork/wiki) and create a virtualenv to host the dependencies and Cogent itself. The installation tutorial below will walk you through the steps.

If you are going to be working with a lot of other PacBio tools, I recommend using Pitchfork. If you are going to be working only on Iso-Seq downstream analysis it is probably easier to go with Anaconda. Either way, you will still need to install GMAP and Mash.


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
git checkout tags/v3.1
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

<a name="pf"/>

## Installing Cogent using Pitchfork


Please read the [Pitchfork wiki] first to familiarize yourself with its general usage.

First, we will clone both the Cogent and the Pitchfork repo.

```
git clone https://github.com/Magdoll/Cogent.git
cd Cogent
git checkout tags/v3.1
cd ../
git clone https://github.com/PacificBiosciences/pitchfork
```

Then we will edit the pitchfork settings so it knows the Cogent repo location as well as other settings. Edit `pitchfork/settings.mk` according to the following template:

```
PREFIX        = /home/UNIXHOME/etseng/pitchfork_work
HAVE_PYTHON   = /opt/python-2.7.9/bin/python
HAVE_OPENBLAS = /mnt/software/o/openblas/0.2.14
HAVE_BOOST    = /mnt/software/b/boost/1.58
HAVE_CMAKE    = /mnt/software/c/cmake/3.2.2/bin/cmake
HAVE_HDF5     = /mnt/software/h/hdf5-tools/1.8.12/centos-6

Cogent_REPO   = /home/UNIXHOME/etseng/GitHub/Cogent
```

where `Cogent_REPO` is the location of your Cogent repo, `PREFIX` is where your pitchfork workspace will be, and you have the appropriate Python and library link locations. Note that you must have Python 2.7.*, so if your default Python is not that (`which python`), then you must change your `$PATH` variable temporarily so the correct version of Python is invoked. In this example case, it is `export PATH=/opt/python-2.7.9/bin/:$PATH`.

Once the paths are correct, you can install Cogent with:
```
make Cogent
```

<a name="gmap"/>

## Installing Minimap2 and Mash

Regardless of whether you installed Cogent using Pitchfork or Anaconda, you need to install GMAP and Mash following instructions below.

(1) GMAP is now replaced by [minimap2](https://github.com/lh3/minimap2) and minimap2 is now required. 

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
$ git checkout -b tofu2 tofu2_v18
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