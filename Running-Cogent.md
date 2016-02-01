Last Updated: 2/1/2016

Cogent consists of two parts: **family finding** and **coding genome reconstruction**. Family finding takes an input fasta file and partitions it into gene families based on k-mer similarity. Then, for each partition (gene family), coding region reconstruction is individually done.


## Family Finding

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


## Coding Genome Reconstruction




 