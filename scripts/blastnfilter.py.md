[blast]: http://blast.ncbi.nlm.nih.gov/Blast.cgi
[d3r]: https://github.com/nbcrrolls/D3R

**blastnfilter.py** filters candidate molecules via [blast][blast]. 

**Usage**
```BASH
usage: blastnfilter --nonpolymertsv --sequencetsv --crystalpH --pdbblastdb
--pdbdb --compinchi --outdir
```

**Example list of output files from blastnfilter.py**

         <--outdir path>/
                         summary.txt
                         blastnfilter.log
                         X123.txt
                         YDXH.txt
                         .
                         .

    
**Breakdown of files output from blastnfilter.py**

[summary.txt](summary.txt)

[blastnfilter.log](blastnfilter.log)

Zero or more [pdbid.txt](pdbid.txt) files, one for each "acceptable" hit.