The data file standard formats that the system directly supports are the following:
- __BED6:__	http://genome.ucsc.edu/FAQ/FAQformat.html#format1
- __BedGraph:__	http://genome.ucsc.edu/goldenPath/help/bedgraph.html
- __NarrowPeak:__	http://genome.ucsc.edu/FAQ/FAQformat.html#format12
- __BroadPeak:__	http://genome.ucsc.edu/FAQ/FAQformat.html#format13
- __VCF:__ https://samtools.github.io/hts-specs/VCFv4.2.pdf


The user can upload data files in any of the above format, or in *Custom* *GTF* or *TAB-delimited* format by providing a XML schema file describing the fields and their type of own data files.
To create a own XML schema file, it is recommended to download one of the ready to use XML schemas in the [_gmql_conf_](https://github.com/DEIB-GECO/GMQL-WEB/tree/master/conf/gmql_conf) folder and modify the described field names and types according to the own *GTF* or *TAB-delimited* data file format. (In the XML schema file, field type is defined by the *type* attribute in the *gmqlSchema* element.)



For details about GMQL schema format in XML, please check the directory [GMQL-WEB/conf/gmql_conf/](https://github.com/DEIB-GECO/GMQL-WEB/tree/master/conf/gmql_conf) and paper Masseroli,M. *et al*. (2016) Modeling and interoperability of heterogeneous genomic big data for integrative processing and querying. *Methods*, 111, 3-11. [_PDF_] (http://ac.els-cdn.com/S1046202316303012/1-s2.0-S1046202316303012-main.pdf?_tid=4634201e-8fb1-11e6-8d5e-00000aab0f6c&acdnat=1476190403_6a5315db43a36c062daba90eb3d29e0a)
