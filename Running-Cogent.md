Last Updated: 2/1/2016

Cogent consists of two parts: **family finding** and **coding genome reconstruction**. Family finding takes an input fasta file and partitions it into gene families based on k-mer similarity. Then, for each partition (gene family), coding region reconstruction is individually done.

To run family finding, use `run_mash.py`:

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