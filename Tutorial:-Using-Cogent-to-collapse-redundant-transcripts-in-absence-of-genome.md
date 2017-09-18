Last Updated: 09/18/2017

This tutorial describes the use case for when:

1. There is no reference genome
2. There is Iso-Seq data (HQ isoform sequences) that have been processed through Cogent (follow [tutorial here](https://github.com/Magdoll/Cogent/wiki/Running-Cogent)).

And you would like to:

* Obtain a final set of unique (non-redundant) transcript isoforms


***

## Prerequisite

You will need the following files:
1. Iso-Seq output (HQ isoform sequences). This file is usually called `hq_isoforms.fasta`.
2. Cogent family finding output file. This would be called `test_human.partition.txt` in the tutorial.
3. Cogent reconstruction output. If you followed the [tutorial](https://github.com/Magdoll/Cogent/wiki/Running-Cogent), and say the directory is `test_human/`, then the output files are `test_human/*/cogent2.renamed.fasta`.


## Creating the "fake genome" 

We will create a fake genome that consists of all the Cogent reconstructed contigs and the "unassigned" HQ isoforms. The "unassigned" HQ isoforms are isoforms that did not have a similarity hit to any other isoforms during the family finding part of Cogent. 

### Getting the unassigned sequences

Use the commands below to extract just the unassigned sequences. You will need `get_seqs_from_list.py` from the [Cupcake repository](https://github.com/Magdoll/cDNA_Cupcake/wiki/Sequence-Manipulation-Wiki) (no installation required).

```
$ export PATH=$PATH:<path_to_Cupcake>/sequence
$ tail -n 1 test_human.partition.txt | tr ',' '\n'  > unassigned.list
$ get_seqs_from_list.py hq_isoforms.fasta unassigned.list > unassigned.fasta
```

### Concatenate unassigned with Cogent contigs

Next we will create a "fake genome" by concatenating all Cogent output with the unassigned:

```
$ mkdir collected
$ cd collected
$ cat ../test_human/*/cogent2.renamed.fasta ../unassigned.fasta > cogent.fake_genome.fasta
```


## Collapsing redundant isoforms

We will build the GMAP index and run GMAP alignment, followed by the collapse script.

```
$ gmap_build -D . -d fake_genome cogent.fake_genome.fasta
$ gmap -D . -d fake_genome -f samse -n 0 -t 30 \
   hq_isoforms.fasta > hq_isoforms.fasta.sam 2> \
   hq_isoforms.fasta.sam.log
```




