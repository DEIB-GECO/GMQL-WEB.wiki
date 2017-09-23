# GMQL-WEB Installation

## Requirements

- Linux (Ubuntu/Debian is recommended)
- JDK 8 or higher
- sbt 0.13.8 or higher (please check [Installing sbt on Linux][sbt-installation])
- Hadoop Installation 2.7.x or higher (only in Cluster mode, check the [configurations][GMQL-configurations]).
  > Guide for Hadoop installation can be found in [Hadoop installation][hadoop-installation] website.

- Maven installation (3 or greater) :
	- You can use this command in terminal (Ubuntu/Debian):

        _(You’ll need superuser privileges to do so, hence the sudo)_

        ```shell
        # apt-get install maven
        ```


	- Or please, check [maven installation][maven-installation] website.
- Git installed:
	- You can use this command in terminal (Ubuntu/Debian):

        _(You’ll need superuser privileges to do so, hence the sudo)_

		```shell
        # apt-get install git
        ```

	- Or please, check [Git installation][git-installation] website.

- Updated GMQL package is installed into the local repository (described in [Installation of GMQL package][gmql-package-install] section)

[gmql-package-install]: #installation-of-gmql-package
## Installation of GMQL package
As a first step, you need to download and compile the latest source code of [GMQL] project into your local directory:

```shell
$ git clone https://github.com/DEIB-GECO/GMQL.git
```

> **Note:** If you have already did previous step, please update the your local folder by entering into that directory and synchronize with the latest version with the command below:

```shell
$ cd GMQL
$ git pull
$ cd ..
```

And then compile and install the project in your local maven repository:

```shell
$ cd GMQL
$ mvn install
$ cd ..
```




## Installation of GMQL WEB package
### Download and deploy
If compilation and installation of [GMQL] project is successful, then the latest version of the [GMQL-WEB] package is ready to be downloaded and deployed. First of all, download the source code of the project:

```shell
$ git clone https://github.com/DEIB-GECO/GMQL-WEB.git
```


>**Note:** If you have already did previous step, please update your local folder by entering into that directory and synchronize with the latest version with the command below:

>```shell
>$ cd GMQL-WEB
>$ git pull
>$ cd ..
>```




And then deploy the GMQL-WEB application:

```shell
$ cd GMQL-WEB
$ sbt dist
$ cd ..
```


If the deployment is successful, then you can see a message similar to the one below:
> \[info\] Your package is ready in /path/to/project/GMQL-WEB/target/universal/gmql-rest-\<VERSION\>.zip

Please copy the file where you like to initiate your application and then unzip the created package.

> You can use the commands to unzip the package; then, change the directory to the unzipped one:
> ```shell
> $ cp target/universal/gmql-rest-\<VERSION\>.zip /path/to/install/
> $ cd /path/to/install/
> $ unzip gmql-rest-\<VERSION\>.zip
> $ cd gmql-rest-\<VERSION\>.zip
> ```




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

Note: You can use **LIB_DIR_LOCAL** to your local maven repository directory( _~/.m2/repository/it/polimi/genomics/GMQL-Cli/2.0/_)



## Application server start
After the configuration has been done, you can start the application server with the command below:

```shell
$ bin/gmql-rest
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
