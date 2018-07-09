# GMQL-WEB Installation

## Requirements

- Linux (Ubuntu/Debian is recommended)
- JDK 8 or higher

## Installation
### Download
Download the latest stable version from the https://github.com/DEIB-GECO/GMQL-WEB/releases, unzip it and get into the unzipped folder. 


### Configuration
#### Application configuration
For the framework, you need to configure _conf/application.conf_ file. It is important to set the parameters below before starting the application:


```
databasePath="~/gmql/gmql.database"
play.http.context=/gmql-rest/
http.port=8000
```


where
>**databasePath**: shows where the user database is saved as a single file in your local file system.

>**play.http.context**: is the application main url

>**http.port**: is the port where the web server is running


**Note:** if you want to enable [play-mailer] for the user password recovery module, please check the [documentation][play-mailer-2.4] and apply it in the _conf/application.conf_ file.


#### GMQL core configuration
For all the parameters that need to be defined here, please refer to [GMQL configurations][GMQL-configurations] documentation.
These files are available in the _conf/gmql-conf_ directory.


## Application server start
After the configuration has been done, you can start the application server with the command below:

```shell
$ sh bin/gmql-web
```


[GMQL]: https://github.com/DEIB-GECO/GMQL
[GMQL-WEB]: https://github.com/DEIB-GECO/GMQL-WEB

[sbt-installation]: http://www.scala-sbt.org/0.13/docs/Installing-sbt-on-Linux.html


[git-installation]: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
[GMQL-configurations]: https://github.com/DEIB-GECO/GMQL/wiki/Configurations
[hadoop-installation]: https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-common/SingleCluster.html
[maven-installation]: https://maven.apache.org/install.html

[play-mailer]: https://github.com/playframework/play-mailer
[play-mailer-2.4]: https://github.com/playframework/play-mailer/blob/4bdc0cd58e0978f289891807d3ac158ce620e81f/README.adoc