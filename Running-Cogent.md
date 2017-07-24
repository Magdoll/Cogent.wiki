Last Updated: 07/24/2017

Cogent consists of two parts: **family finding** and **coding genome reconstruction**. Family finding takes an input fasta file and partitions it into gene families based on k-mer similarity. Then, for each partition (gene family), coding region reconstruction is individually done.


If you installed Cogent using [Anaconda](https://github.com/Magdoll/Cogent/wiki/Installing-Cogent#conda), you'll first activate the environment via:

```
export PATH=$HOME/anaconda2/bin:$PATH
source activate anaCogent
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:<your_dir>/Cogent/Complete-Striped-Smith-Waterman-Library/src
export PYTHONPATH=$PYTHONPATH:<your_dir>/Cogent/Complete-Striped-Smith-Waterman-Library/src
```

If you installed Cogent using [Pitchfork](https://github.com/Magdoll/Cogent/wiki/Installing-Cogent#pf), you'll first activate the environmnet via:

```
bash --init-file <pitchfork_workspace>/setup-env.sh
```

where `<pitchfork_workspace>` is what you specified via `PREFIX=` in `settings.mk`.

(you can always put the three `export` statements in `~/.bash_profile` so it is already in your environment when you log in).


## Family Finding

<a name="findsmall"/>

### Running Family Finding for a small dataset

If you have more than 20,000 sequences as input, it is recommended that you use the steps from <a href="#findbig">Family Finding for large dataset</a> instead.

First, we need to create the k-mer profile of the input and calculate pairwise distances. To do so:

```
usage: run_mash.py [-h] [-k SKETCH_SIZE] [-d MIN_DIST]
                   [--chunk_size CHUNK_SIZE] [--cpus CPUS] [--version]
                   fasta_filename
```

where `k` is the k-mer size (default: 30). The script does the following:

1. Split the input fasta file into chunks of `chunk_size`. 
2. For each chunk, compute the k-mer profile.
3. For each pair of chunks, compute the k-mer similarity (distance).
4. Combine the chunk files into a single output file.

To speed up the process, step (2) and (3) can be parallelized as indicated by `cpus`. The output will be `<fasta_filename>.k<sketch_size>.dist`. 

Using the [example fasta file](https://github.com/Magdoll/Cogent/blob/master/test_data/test_human.fa), the command is:

```
run_mash.py -k 30 test_human.fa
```


Then, we process the distance file and create the partitions:

```
usage: process_kmer_to_graph.py [-h] [-c COUNT_FILENAME]
                                [--sim_threshold SIM_THRESHOLD]
                                [--ncut_threshold NCUT_THRESHOLD] [--version]
                                fasta_filename dist_filename output_prefix
```

The `count_filename` is optional. It is used to keep track of how many FL reads (or some abundance information) is associated with each input fasta sequence. See an example [count file](https://github.com/Magdoll/Cogent/blob/master/test_data/test_human.weights). If the count file is not given then every sequence is assumed to have a count of 1. Currently, the counts are being used to do a majority vote in error correcting minor sequence differences during the reconstruction phase.

On our example data, the command would be:

```
process_kmer_to_graph.py -c test_human.weights test_human.fa test_human.fa.k30.dist \
  test_human
```

This would generate an output log file `test_human.partition.txt` and for each partition (gene family), a subdirectory called `test_human/<partition_number>` which contains the subset of fasta seqeuences belonging to that family. Note that sequences that don't belong to any partition (because it has no similarity with other sequences) will be "unassigned" and noted in the partition log file.

For the example dataset, two partitions are created:

```
Partition   Size    Members
0   10  PB.58.29,PB.58.28,PB.58.24,PB.58.34,PB.58.14,PB.58.8,PB.58.4,PB.58.5,PB.58.3,PB.58.1
2   9   PB.246.8,PB.246.2,PB.246.41,PB.246.6,PB.246.4,PB.246.5,PB.246.15,PB.246.17,PB.246.18
#unassigned:
```

<a name="findbig"/>

### Running Family Finding for a large dataset

If you have less than 20,000 sequences as input, it is recommended that you use the steps from <a href="#findsmall">Family Finding for small dataset</a> instead.

In order to run family finding for a large dataset, you need to have [minimap](https://github.com/lh3/minimap) and [Cupcake](https://github.com/Magdoll/cDNA_Cupcake) installed. 

Once minimap is compiled, you can add it to `$PATH` variable.

To verify that you have minimap working, make sure that the following works at command line:
```
bash-4.1$ minimap
Usage: minimap [options] <target.fa> [query.fa] [...]
Options:
  Indexing:
    -k INT     k-mer size [15]
    -w INT     minizer window size [{-k}*2/3]
    -I NUM     split index for every ~NUM input bases [4G]
    -d FILE    dump index to FILE []
    -l         the 1st argument is a index file (overriding -k, -w and -I)
  Mapping:
    -f FLOAT   filter out top FLOAT fraction of repetitive minimizers [0.001]
    -r INT     bandwidth [500]
    -m FLOAT   merge two chains if FLOAT fraction of minimizers are shared [0.50]
    -c INT     retain a mapping if it consists of >=INT minimizers [4]
    -L INT     min matching length [40]
    -g INT     split a mapping if there is a gap longer than INT [10000]
    -T INT     SDUST threshold; 0 to disable SDUST [0]
    -S         skip self and dual mappings
    -O         drop isolated hits before chaining (EXPERIMENTAL)
    -P         filtering potential repeats after mapping (EXPERIMENTAL)
    -x STR     preset (recommended to be applied before other options) []
               ava10k: -Sw5 -L100 -m0 (PacBio/ONT all-vs-all read mapping)
  Input/Output:
    -t INT     number of threads [3]
    -V         show version number

See minimap.1 for detailed description of the command-line options.
```

To install Cupcake:

```
$ git clone https://github.com/Magdoll/cDNA_Cupcake.git
$ cd cDNA_Cupcake
$ git checkout -b tofu2 tofu2_v14
$ python setup.py build
$ python setup.py install
```


## Coding Genome Reconstruction

Reconstruction for each gene family is an independent process and can be run separately using `reconstruct_contig.py`:

```
usage: reconstruct_contig.py [-h] [-D GMAP_DB_PATH] [-d GMAP_SPECIES]
                             [--small_genome] [--version]
                             dirname
```

The GMAP parameters are optional. If you happen to have a reference genome (no matter how poor or fragmented), if you specify the GMAP directory and name, after reconstructing the coding genome using the transcript sequences only, the script will additionally align both the input fasta sequence (`in.fa`) and the reconstructed contig (`cogent2.fa`) to the ref genome for your convenience.

By default, `gmapl` is used, which targets genomes of sizes > 3GB. If your genome is smaller, use the `--small_genome` option to revert back to using `gmap`.

For the example dataset, we can run the two Cogent jobs:

```
reconstruct_contig.py test_human/0
reconstruct_contig.py test_human/2
```

The output file is `cogent2.fa` which contains the reconstructed contig(s). Additionally, `in.trimmed.fa.cogent2.gff` is the GMAP alignment of the input fasta to the reconstructed contig(s). 

For the example dataset, partition `0` outputs 1 contig and partition `2` outputs 2 contigs.

To automatically generate the batch commands for each partition, use:
```
usage: generate_cmds_for_cogent.py [-h] [-D GMAP_DB_PATH] [-d GMAP_SPECIES]
                                   [--small_genome]
                                   dirname
```

For our example dataset, it would be:
```
generate_cmds_for_cogent.py test_human/
```








 