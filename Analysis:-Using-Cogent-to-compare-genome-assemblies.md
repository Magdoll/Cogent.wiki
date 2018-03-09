Last Updated: 08/31/2017

**NOTE: THIS WIKI IS NOT YET FINISHED**

One of the usages of Cogent is to compare against a freshly finished genome assembly or even multiple versions of that assembly.

***

* <a href="#align">Align Cogent results to genome</a>
* <a href="#tally">Tally Cogent results</a>


***

<a name="align"/>

### Align Cogent results to genome

If you ran `reconstruct_contig.py` supplied with the genome you want to compare against, then you can skip this step.

Otherwise, you will need to run the script below.

```
usage: run_additional_gmap_for_cogent.py
       [-h] [-D GMAP_DB_PATH] [-d GMAP_SPECIES] [--small_genome]
       [--force_rerun]
       cogent_dir
```

An example would be:

```
$ python run_additional_gmap_for_cogent.py pig/ -D /HOME/GMAP_DB -d pig --small_genome > cmd
```

The output `cmd` file will consist of a series of GMAP commands that you can execute directly at command line or split up and submit through cluster systems for speed up.

When you are done, in every Cogent directory, you should see the following files:

```
cogent2.fa.pig.gff
in.trimmed.fa.pig.gff
```






