```
port=8000
curl -F "datafile=@data/dixon2012-h1hesc-hindiii-allreps-filtered.1000kb.multires.cool" \
    -F "filetype=cooler" \
    -F "datatype=matrix" \
    -F "uid=aa" http://localhost:${port}/tilesets/ \
    -F "coordSystem=hg19"

curl -F "datafile=@data/Dixon2012-J1-NcoI-R1-filtered.1000kb.multires.cool" \
    -F "filetype=cooler" \
    -F "datatype=matrix" \
    -F "uid=ma" http://localhost:${port}/tilesets/ \
    -F "coordSystem=hg19"

curl -F "datafile=@data/wgEncodeCaltechRnaSeqHuvecR1x75dTh1014IlnaPlusSignalRep2.hitile" \
    -F "filetype=hitile" \
    -F "datatype=vector" \
    -F "uid=bb" http://localhost:${port}/tilesets/ \
    -F "coordSystem=hg19"

curl -F "datafile=@data/gene_annotations.short.db" \
    -F "filetype=beddb" -F"datatype=gene-annotation" \
    -F "uid=dd" localhost:${port}/tilesets/ \
    -F "name=Gene annotations" \
    -F "coordSystem=hg19"

curl -F "datafile=@data/gene-annotations.db" \
    -F "filetype=beddb" \
    -F"datatype=gene-annotation" \
    -F "name=Gene Annotations" \
    -F "uid=ee" localhost:${port}/tilesets/ \
    -F "coordSystem=hg19"

curl -X "DELETE" localhost:${port}/tilesets/f/
curl -F "datafile=@data/arrowhead_domains_short.txt.multires.db" \
    -F "filetype=bed2ddb" \
    -F"datatype=arrowhead-domains" \
    -F "name=Arrowhead domains" \
    -F "uid=f" localhost:${port}/tilesets/ \
    -F "coordSystem=hg19"

curl -X "DELETE" localhost:${port}/tilesets/i/
curl -F "datafile=@data/hiccups_loops_short.txt.multires.db" \
    -F "filetype=bed2ddb" \
    -F"datatype=hiccups-loops" \
    -F "name=HiCCUPS loops" \
    -F "uid=i" localhost:${port}/tilesets/ \
    -F "coordSystem=hg19"
```