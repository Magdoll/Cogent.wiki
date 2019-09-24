Last Updated: 09/24/2019

***
* <a href="#best">How to use Cogent? Best Practice Guide</a>
    * <a href="#bad">Working with unmapped or badly-mapped Iso-Seq transcripts only</a> 
* <a href="#use">How to run Cogent</a>
    * <a href="#findsmall">Running Family Finding for a small dataset</a>
    * <a href="#findbig">Running Family Finding for a big dataset</a>
    * <a href="#recon">Coding Genome Reconstruction</a>
    * <a href="#blast">(Optional) Running BLASTN against non-redundant database</a>
    * <a href="#trouble">Troubleshooting failed reconstructions</a>
* <a href="#tally">Tallying Cogent reconstruction results</a>

***

<a name="best"/>

# How to use Cogent? Best Practice Guide

Cogent is a supplement to the lack of a complete reference genome. If all your Iso-Seq transcripts map well back to the reference genome, you don't need Cogent! So, let's only work on the unmapped and badly-mapped transcripts by retrieving them from the result of genome mapping. 

![](https://raw.githubusercontent.com/Magdoll/images_public/master/Cogent_figures/Cogent_workflow.png)

<a name="bad"/>

### Working with unmapped or badly-mapped Iso-Seq transcripts only

Whether you are using [Cupcake](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step) or [TAMA](https://github.com/GenomeRIK/tama), you should be able to pull out unmapped or badly-mapped Iso-Seq transcripts to serve as input to Cogent.

Below we will show an example of running the [Cupcake collapse](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step) script and fishing out just the unmapped and badly-mapped transcripts.

First, we run collapse script using 99% coverage and 95% identity - any transcript that is unmapped or mapped with coverage or identity below threshold will be filtered.

```
minimap2 -ax splice -t 30 -uf --secondary=no [genome].fasta hq.fasta > hq.fasta.sam

sort -k 3,3 -k 4,4n hq.fasta.sam > hq.fasta.sorted.sam

collapse_isoforms_by_sam.py --input hq.fasta -s hq.fasta.sorted.sam \
    -c 0.99 -i 0.95 -o hq.5merge
```

Now we will use the script [get_bad_or_unmapped_hq.py](https://github.com/Magdoll/Cogent/blob/master/Cogent/helper_scripts/get_bad_or_unmapped_hq.py) to fish out the unmapped or badly mapped transcripts.

```
python <path_to_Cogent>/get_bad_or_unmapped_hq.py \
       hq.fasta hq.5merge
```

The output fasta is `hq.5merge.badmapped.fasta`. This will be the input file to Cogent in the following sections.


<a name="use"/>

# How to run Cogent

Cogent consists of two parts: **family finding** and **coding genome reconstruction**. Family finding takes an input fasta file and partitions it into gene families based on k-mer similarity. Then, for each partition (gene family), coding region reconstruction is individually done.


If you installed Cogent using [Anaconda](https://github.com/Magdoll/Cogent/wiki/Installing-Cogent#conda), you'll first activate the environment via:

```
export PATH=$HOME/anaconda2/bin:$PATH
source activate anaCogent
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:<your_dir>/Cogent/Complete-Striped-Smith-Waterman-Library/src
export PYTHONPATH=$PYTHONPATH:<your_dir>/Cogent/Complete-Striped-Smith-Waterman-Library/src
```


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
run_mash.py -k 30 --cpus=12 test_human.fa
```


Then, we process the distance file and create the partitions:

```
usage: process_kmer_to_graph.py [-h] [-c COUNT_FILENAME]
                                [--sim_threshold SIM_THRESHOLD]
                                [--ncut_threshold NCUT_THRESHOLD] [--version]
                                fasta_filename dist_filename output_dir output_prefix
```

The `count_filename` is optional. It is used to keep track of how many FL reads (or some abundance information) is associated with each input fasta sequence. See an example [count file](https://github.com/Magdoll/Cogent/blob/master/test_data/test_human.weights). If the count file is not given then every sequence is assumed to have a count of 1. Currently, the counts are being used to do a majority vote in error correcting minor sequence differences during the reconstruction phase.

On our example data, the command would be:

```
process_kmer_to_graph.py -c test_human.weights test_human.fa test_human.fa.s1000k30.dist \
  test_human/ human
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

You will to have [Minimap2 and Cupcake installed](https://github.com/Magdoll/Cogent/wiki/Installing-Cogent#cupcake). If you did not, please read the [tutorial](https://github.com/Magdoll/Cogent/wiki/Installing-Cogent#cupcake) and do so.

It is also recommended that you first learn the ropes of how family finding works with a smaller test set (say, taking the first 1000 sequences from your full dataset) and going through the exercise of running family finding on a small dataset first.
 
Family Finding on a large dataset consists of several steps:
1. Use minimap2 to roughly group input data into "bins"
2. In each "bin", apply the fine-grained, MASH-based family finding for the small dataset above.
3. Combine the output report from each "bin"

#### Using Minimap2 to generate bins


We need to first rename or symbolic link the input file to `isoseq_flnc.fasta`.

```
$ ln -s test_human.fa isoseq_flnc.fasta
$ run_preCluster.py --cpus=20 
```

When completed, you will see an output directory `preCluster_out/<bins>` and `preCluster.cluster_info.csv`, among several other files.


We will then generate batch commands to run family finding on each bin:

```
$ generate_batch_cmd_for_Cogent_family_finding.py --cpus=12 --cmd_filename=cmd preCluster.cluster_info.csv preCluster_out test_human
```

This will generate a bash file `cmd` that has the following:

```
cd preCluster_out/2
run_mash.py -k 30 --cpus=20 ...
process_kmer_to_graph.py ...
cd preCluster_out/4
run_mash.py -k 30 --cpus=20  ...
process_kmer_to_graph.py ...
```

So every 3 lines is the complete command for processing a bin. You can either run the bash script locally or split them up into smaller chunks and run them in parallel. Note that each chunk will use 20 CPUs because of `--cpus=20`.

You can use this simple bash script below to check that all runs completed:
```
#!/bin/bash

counter=0
for d in preCluster_out/* ; do
    arr=(${d/\// })
    FILE=$d/${arr[1]}".partition.txt";
    if [ ! -f $FILE ]; then
        echo "$d failed. Please re-run."
        counter=$((counter+1))
    fi
done

if [ $counter -eq 0 ]; then
    echo "All bins completed! Proceed to reconstruction."
else
    echo "Some bins failed. Please re-run them."
fi
```

#### Combine the partition output from each bin

Below is a quick way to combine the partition output from different bins:

```
$ printf "Partition\tSize\tMembers\n" > final.partition.txt
$ ls preCluster_out/*/*partition.txt | xargs -n1 -i sed '1d; $d' {} | cat >> final.partition.txt
```

#### Optionally cleaning up
It is now safe to delete the preclustering directory if you want:

```
# remove preclustering stuff, don't need them anymore
$ rm -rf preCluster_out/
$ rm -rf preCluster.*
```



You can now move on to coding genome reconstruction on each family.

<a name="recon"/>

## Coding Genome Reconstruction

Reconstruction for each gene family is an independent process and can be run separately using `reconstruct_contig.py`:

```
usage: reconstruct_contig.py [-h] [-k KMER_SIZE]
                             [-p OUTPUT_PREFIX] [-G GENOME_FASTA_MMI]
                             [-S SPECIES_NAME]
                             dirname
```

The `-G GENOME_FASTA_MMI` and `-S SPECIES_NAME` is optional. If you happen to have a reference genome (no matter how poor or fragmented), if you specify the reference genome fasta (or `.mmi` file if you already ran index building for minimap2), after reconstructing the coding genome using the transcript sequences only, the script will additionally align both the input fasta sequence (`in.fa`) and the reconstructed contig (`cogent2.fa`) to the ref genome using minimap2.


For the example dataset, we can run the two Cogent jobs:

```
reconstruct_contig.py -G <path_to>/hg38.mmi -S human test_human/human_0/
reconstruct_contig.py -G <path_to>/hg38.mmi -S human test_human/human_2/
```

The output file is `cogent2.fa` which contains the reconstructed contig(s). Additionally, `in.trimmed.fa.human.sam` is the minimap2 alignment of the input fasta to the reconstructed contig(s) and `cogent2.fa.human.sam` is the Cogent reconstructed output mapped to the reference genome.

For the example dataset, partition `0` outputs 1 contig and partition `2` outputs 2 contigs.

To automatically generate the batch commands for each partition, use:
```
usage: generate_batch_cmd_for_Cogent_reconstruction.py [-h] 
                                  [-G GENOME_FASTA_MMI] [-S SPECIES_NAME]
                                  dirname
```

For our example dataset, it would be:
```
generate_batch_cmd_for_Cogent_reconstruction.py \
    -G <path_to>/hg38.mmi \
    -S human test_human/
```

This generates a command file where each line is a single reconstruction job that you can parallelize:

```
reconstruct_contig.py test_human/human_0 -p human_0 -S human 
reconstruct_contig.py test_human/human_1 -p human_1 -S human  
reconstruct_contig.py test_human/human_2 -p human_2 -S human  
```

<a name="blast"/>

## (Optional) Running BLASTN against non-redundant database

It can be helpful to run the input files (`in.fa` in each Cogent directory) against the NCBI non-redundant database to see if certain Iso-Seq transcripts that don't map to the reference genome are supported by orthogonal evidence. Sometimes, you might find that unmapped Iso-Seq transcripts are actually bacterial or viral transcripts!

Cogent provides a helper script [run_blast.sh](https://github.com/Magdoll/Cogent/blob/master/Cogent/helper_scripts/run_blast.sh). You will need to modify this script to point to your local NR database.

```
#!/bin/bash

INPUT=$1   # input should be <cogent_dir>/in.fa or <cogent_dir>/in.trimmed.fa
DB=<path_to>/ncbi/nt
OUTPUT=${INPUT}.blastn

blastn -task megablast -db ${DB} -query ${INPUT} \
       -evalue 0.1 -num_alignments 1 -parse_deflines \
        -outfmt '7 qaccver saccver stitle pident length \
         mismatch gapopen qstart qend sstart send evalue bitscore' \
       -num_threads 12 >${OUTPUT}
```

You can use the following linux command to generate batch command to run BLASTN for each Cogent directory:

```
ls -1d test_human/*|xargs -n1 -i echo "bash run_blast.sh {}/in.fa" 
```

The BLASTN output will be named `in.fa.blastn` in each Cogent directory.


<a name="trouble"/>

## Troubleshooting failed reconstructions

### Finding failed reconstruction jobs

Each completed reconstruction job must have a `cogent2.fa`, which is the output. You can modify the following bash script (just replace `test_human` with your directory name) to identify failed jobs.

```
#!/bin/bash

counter=0
DIRNAME='test_human'

for d in $DIRNAME/* ; do
    FILE=$d/cogent2.fa
    if [ ! -f $FILE ]; then
        echo "$d failed. Please re-run."
        counter=$((counter+1))
    fi
done

if [ $counter -eq 0 ]; then
    echo "All jobs completed! Proceed to reconstruction."
else
    echo "Some jobs failed. Please re-run them."
fi
```

For jobs that failed, here is a potential fix. **The most common reason a reconstruction job failed is due to undetected cycles in the graph**. Turning on the slower but more accurate cycle detecter (`--nx_cycle_detection`) or using a larger kmer (`-k`) usually helps. For example, you could try the following until the job completes:

```
$ cd <a_failed_job_directory>
$ reconstruct_contig.py --nx_cycle_detection -k 40 .   # still failed, try bigger k
$ reconstruct_contig.py --nx_cycle_detection -k 50 .   # still failed, try bigger k
$ reconstruct_contig.py --nx_cycle_detection -k 60 .   # success
```
A bigger k-mer can mean slightly worse reconstruction (the most direct result is producing more contigs), but it's better than having no output.

 
<a name="tally"/>

## Tallying Cogent Reconstruction Results

After all Cogent reconstruction jobs are completed, use the helper script [tally_Cogent_contigs_per_family.py](https://github.com/Magdoll/Cogent/blob/master/Cogent/helper_scripts/tally_Cogent_contigs_per_family.py) to get a summary.

```
python <path_to>/helper_scripts/tally_Cogent_contigs_per_family.py \
  test_human/ hg38 human_output
  --blastn in.fa.blastn
```

The summary output file `human_output.family_summary.txt` contains the following:

1. `gene_family` - Cogent directory name
2. `input_size` - Number of Iso-Seq transcripts
3. `num_Cogent_contigs` - Number of reconstructed sequences. This is the number of sequences in `cogent2.fa`. Ideally, we want this number to be 1. However, in many cases, there is not enough information from the Iso-Seq transcripts alone to resolve exon-exon ambiguities.
4. `num_genome_contig` - How many distinct chromosomes in the reference genome did the sequences from `cogent2.fa` map back to. If `num_genome_contig` is 0, this means it is a *missing gene*. If `num_genome_contig` is 1, this means this gene family maps back to a continuous segment on the reference. If `num_genome_contig` is greater than 1, it could be a *broken gene (mis-assembly)* or that this Cogent family contains multiple highly similar genes.
5. `genome_cov` - The total alignment coverage of `cogent2.fa` to the genome.
6. `genome_acc` - The total alignment identity of `cogent2.fa` to the genome.
7. `genome_chimeric` - If true, `cogent2.fa` maps to multiple chromosomes.
8. `genome_contigs` - Chromosome or contig names `cogent2.fa` maps to.
9. `num_blastn` - Number of sequences in `in.fa` that have a BLASTN hit.
10. `blastn_best` - Description of the best BLASTN hit for all transcripts in `in.fa`.