* CLAS12 dependancies should be changed in the pom.xml file
* As of writing this, the CLAS12 maven repository was up to date. However there was no software management tool available to ensure this projects CLAS12 dependencies stayed upto date. Therefore it is recommended that the pom.mxl file be changed to point to the latest CLAS12 COATJava needed to analyze data if CLAS12 does not update their Maven repository. See [class12-offline-software](https://github.com/mckunkel/clas12-offline-software) for instructions on how to build the COATJava libraries.
* _If building on the JLab cluster for the first time, it is needed to run_** ``` perl setupMaven.pl ```  

1. Clone the repository 
1. Update pom.xml to latest COATJava
1. Perform a ``` mvn package ``` in the main directory of the project (i.e. where the pom.xml file is)
1. There will be a jar file in the target directory /target/DCFaultFinderApp-jar-with-dependencies.jar
1. Run this jar as java -jar DCFaultFinderApp-jar-with-dependencies.jar

* If you are building the clas12-offline-software from source, the following is needed
* Once COATJava is built
* Run this command in the clas12-offline-software directory to install COATJava into your .m2 directory
```
mvn install:install-file -Dfile=coatjava/lib/clas/coat-libs-5.1-SNAPSHOT.jar -DgroupId=org.jlab.coat -DartifactId=coat-libs -Dversion=5.1-SNAPSHOT -Dpackaging=jar 
```
* Remove these lines from the pom.xml file located in the FaultFinder directory
```
<repositories>
<repository>
<id>clas12maven</id>
<url>https://clasweb.jlab.org/clas12maven</url>
</repository>
</repositories>
```
* Rerun step 3 - 4

 
