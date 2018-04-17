The file formats that the system directly supports are the following:
- __BED6:__	http://genome.ucsc.edu/FAQ/FAQformat.html#format1
- __BedGraph:__	http://genome.ucsc.edu/goldenPath/help/bedgraph.html
- __NarrowPeak:__	http://genome.ucsc.edu/FAQ/FAQformat.html#format12
- __BroadPeak:__	http://genome.ucsc.edu/FAQ/FAQformat.html#format13
- __VCF:__ https://samtools.github.io/hts-specs/VCFv4.2.pdf


A user can upload in *Custom* format to use their own *GTF* or *TAB* format.
It is recommended to download one of the ready to use the schema in the [_gmql_conf_](https://github.com/DEIB-GECO/GMQL-WEB/tree/master/conf/gmql_conf) folder and correct field definition with respect to their datasets.
The file type is defined by *type* attribute in the *gmqlSchema* element.



For details in GMQL schema format in XML, please check the directory [GMQL-WEB/conf/gmql_conf/](https://github.com/DEIB-GECO/GMQL-WEB/tree/master/conf/gmql_conf).
