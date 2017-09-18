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



