# Instructions for using the DCFaultFinder on MacOS
## Install Maven 3 is not already installed
1. Since 10.6.8 MacOSx Snow Leopard Mac OS X comes with Apache Maven 3 built in
1. If there is no current build, best (authors opinion) method to install Apache Maven 3 is through homebrew
    1. Install homebrew [Homebrew](https://brew.sh/)
    1. Install Apache maven 3 `brew install maven`

## Install MySQL is not already installed
1. [MySQL install link](https://dev.mysql.com/doc/refman/5.7/en/osx-installation.html)
### The DCFaultFinder is set up to use the credentials of
    1. localhost:3306
    1. user:root
    1. password:
### This can be modified in the class SparkManager.java.

1. Set up the database required for the DCFaultFinder
    1. `mysql -u root -p dc_chan_status < scripts/MacOS/dbSetup.sql`

## Build the package
### In the directory FaulFinder, where the pom.xml file is located
    1. `mvn package`
    1. In the directory target `java -jar DCFaultFinderApp-jar-with-dependencies.jar`
