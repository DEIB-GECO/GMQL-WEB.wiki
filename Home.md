# GMQL-WEB

[GMQL-WEB] project is designed and implemented for make [GMQL] project publicly available and easy to use by biologist and bioinformations.

Two main services has been developed: web service REST API and on top of it, a web interface. Both of them are serving the same functionality which are browsing the datasets of genomic features and biological/clinical metadata that we collected in our system repository such as ENCODE and TCGA, building GMQL queries upon them, and efficiently run such queries on thousands of samples in several heterogeneous datasets. Not only this, by using the user management system, private datasets can be uploaded and used with the ones available in the GMQL system.

The [Play Framework] 2.4 has been used and for all the functionality is RESTful compatible.
All public the functions provided by the project is defined by [SWAGGER] framework as shown in the figure below:

![swagger image][swagger-image]

All the frontend implementation has been done by using [CoffeeScript] and [Less] which are driven again by the Play Framework.

![gmql web image][gmql-web-image]


Two main services has been developed: web service REST API and on top of it, a web interface. Both of them are serving the same functionality which are browsing the datasets of genomic features and biological/clinical metadata that we collected in our system repository such as ENCODE and TCGA, building GMQL queries upon them, and efficiently run such queries on thousands of samples in several heterogeneous datasets. Not only this, by using the user management system, private datasets can be uploaded and used with the ones available in the GMQL system. GMQL REST API is planned to use by external system such as [Galaxy] which is a scientific workflow and data integration system mainly used in the bioinfomatics field, or any languages that can communicate to the REST services over HTTP.


This project has been realized by [GeCo] group.

These interfaces are available in the URL, <http://www.bioinformatics.deib.polimi.it/GMQL/interfaces/>.

[swagger-image]: images/swagger.png "Screen shot from GMQL REST API by using swagger"
[gmql-web-image]: images/gmql-web.png "Screen shot from GMQL REST API by using swagger"

[GMQL]: https://github.com/DEIB-GECO/GMQL
[GMQL-WEB]: https://github.com/DEIB-GECO/GMQL-WEB
[swagger]: https://swagger.io
[Play Framework]: https://www.playframework.com
[Galaxy]: https://galaxyproject.org
[GeCo]: http://www.bioinformatics.deib.polimi.it/geco/
[CoffeeScript]: http://coffeescript.org
[Less]: http://lesscss.org