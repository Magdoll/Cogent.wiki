Last Updated: 09/23/2020

**NOTE!! This tutorial is written for the Python 3.7 version of Cogent**

* <a href="#conda">Installing Cogent using Anaconda</a>
* <a href="#gmap">Installing Minimap2 and Mash</a>
* <a href="#cupcake">Installing Cupcake (optional)</a>
* <a href="#test">Testing Cogent</a>


## Python Prerequisites

Cogent requires several Python libraries:

* Numpy
* Scipy
* Networkx (v2.5 is the current tested version)
* [scikit-image](http://scikit-image.org/)
* Matplotlib
* Biopython
* bx-python 
* PuLP ([pypi](https://pypi.python.org/pypi/PuLP), [conda](https://anaconda.org/conda-forge/pulp))
* [parasail](https://github.com/jeffdaily/parasail)


## External Software Requirement


* [Minimap2](https://github.com/lh3/minimap2), tested on v2.15-r905
* [Mash](https://github.com/marbl/Mash/releases), tested on v2.1.1


<a name="conda"/>

## Installing Cogent using Anaconda

We will first install Anaconda and create a virtualenv under it.

(1) [Download](https://www.continuum.io/downloads) Anaconda latest version.
(2) Install Anaconda according to [tutorial](http://docs.continuum.io/anaconda/install#linux-install)
```
bash ~/Downloads/Anaconda3-2019.07-Linux-x86_64.sh
```

(3) Create an Anaconda environment for Python 3.7
```
export PATH="/home/anacondaPy37/bin:$PATH"
conda -V
conda update conda
conda create -n anaCogent python=3.7 anaconda
// remember to log out log in
export PATH="/home/anacondaPy37/bin:$PATH"
conda activate anaCogent
```

Once you have activated the env, you should see your prompt changing to something like this:

```
(anaCogent)-bash-4.1$
```

(4) Install additional libraries that we need
```
conda install -n anaCogent biopython
conda install -n anaCogent -c bcbio bx-python
conda install -n anaCogent -c conda-forge pulp
conda install -c bioconda parasail-python
```

(5) Clone Cogent and install it
```
cd <your_dir>
git clone https://github.com/Magdoll/Cogent.git
cd Cogent
python setup.py build
python setup.py install
```


Now you should see that Cogent is installed by typing:
```
(anaCogent)-bash-4.1$ run_mash.py --version
run_mash.py Cogent x.y.z
```


<a name="gmap"/>

## Installing Minimap2 and Mash

You need to install minimap2 and Mash following instructions below.

(1) Install [minimap2](https://github.com/lh3/minimap2). 

Once minimap2 is compiled, you can add it to `$PATH` variable.

To verify that you have minimap2 working, make sure that the following works at command line:
```
bash-4.1$ minimap2 --version
2.15-r905
```


(2) Install [Mash](https://github.com/marbl/Mash/releases). Here we download the pre-compiled binary and alias it.

```
cd <your_dir>
wget https://github.com/marbl/Mash/releases/download/vX.Y.Z/mash-Linux64-vX.Y.Z.tar.gz
tar zxvf mash-Linux64-vX.Y.Z.tar.gz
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
$ git checkout 
$ python setup.py build
$ python setup.py install
```



<a name="test"/>

## Testing Cogent


Cogent includes a small example for testing. You can run it multiple ways.

Via unittest:
```
cd <cogent_directory>
python -m unittest Cogent/test/test_cogent.py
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