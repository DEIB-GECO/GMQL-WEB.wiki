The data file standard formats directly supported by the system are the following:
- __BED6:__	http://genome.ucsc.edu/FAQ/FAQformat.html#format1
- __BedGraph:__	http://genome.ucsc.edu/goldenPath/help/bedgraph.html
- __NarrowPeak:__	http://genome.ucsc.edu/FAQ/FAQformat.html#format12
- __BroadPeak:__	http://genome.ucsc.edu/FAQ/FAQformat.html#format13
- __VCF:__ https://samtools.github.io/hts-specs/VCFv4.2.pdf


The user can upload data files in any of the above formats, ensuring to select the correct "File type" value from the "Add/Upload new dataset" feature on the interface.
Alternatively, the user can upload data files in a **Custom** format (either *GTF* or *TAB-delimited*). In this case he/she needs to additionally provide an XML schema file which describes the fields (and their types) used in the data files.
To create one's own XML schema file, it is recommended to download one of the ready-to-use XML schemas in the [GMQL-WEB/conf/gmql_conf/](https://github.com/DEIB-GECO/GMQL-WEB/tree/master/conf/gmql_conf) folder and modify the described field names and types according to one's *GTF* or *TAB-delimited* data file format. Note that, in the XML schema file, field type is defined by the *type* attribute in the *gmqlSchema* element.



For further details on the GMQL schema format in XML, please refer to the folder [GMQL-WEB/conf/gmql_conf/](https://github.com/DEIB-GECO/GMQL-WEB/tree/master/conf/gmql_conf) and the paper Masseroli *et al*. (2016) [[PDF]](http://ac.els-cdn.com/S1046202316303012/1-s2.0-S1046202316303012-main.pdf?_tid=4634201e-8fb1-11e6-8d5e-00000aab0f6c&acdnat=1476190403_6a5315db43a36c062daba90eb3d29e0a).
