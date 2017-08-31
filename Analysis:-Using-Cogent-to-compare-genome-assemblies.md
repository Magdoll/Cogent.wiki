Last Updated: 08/31/2017

One of the usages of Cogent is to compare against a freshly finished genome assembly or even multiple versions of that assembly.


### Align Cogent results to genome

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



