# Project Description

## <a name="hybris_problems">Problems with the Hybris suite</a>
The Hybris suite has some problems which shall be addressed by this plugin:

* [Hybris has to be built at the target system](hybris-suite-problems-detail#target_system)

* [The whole suite has to be compiled if an extension has been updated](hybris-suite-problems-detail#recompilation)
    
* [The Suite is developed for the Eclipse IDE](hybris-suite-problems-detail#eclipse)
    
* [Hybris is using ANT build system](hybris-suite-problems-detail#ant)
    
## <a name="goals">Goals of the Hybris Maven Plugin</a>
Following goals should be achieved by the Hybris Maven Plugin for solving
the problems mentioned above:

* [The plugin should package every extension into an own archive file.](hybris-maven-plugins-goals-detail#package)

* [It should restructure the Hybris suite in that way that it can be imported, compiled and run with Maven.](hybris-maven-plugins-goals-detail#restructure)

## <a name="status">Current status</a>
* Hybris code generator for generating the database model is successfully called

* restructuring the Hybris suite into Maven extensions works

* web extensions are packaged into WAR files

* trying to run extension "hac-web" with Tomcat7 Maven plugin out of the extensions target folder throws Exceptions

* runing "hac-web" with Tomcat7 Maven plugin out of the generated hybris fake structure leads the web extension to start, 
    but it then freezes without throwing any error messages

## <a name="todo">TODOs</a>
* making "hac-web" to start successfully when called with Tomcat7 Maven plugin

* introduce more unit tests for improving code coverage

## <a name="compatibility">Supported Hybris versions</a>
The Hybris Maven Plugin have been tested with following Hybris versions:

**Version** | **Status**
---|---
 5.5.1.1 | work in progress