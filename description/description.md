# Project Description

## <a name="hybris_problems">Problems with the Hybris suite</a>
The Hybris suite has some problems which shall be addressed by this plugin:

* <a href="Hybris-suite-problems---detail#target_system">Hybris has to be built at the target system</a>

* <a href="Hybris-suite-problems---detail#recompilation">The whole suite has to be compiled if an extension has been updated</a>
    
* <a href="Hybris-suite-problems---detail#eclipse">The Suite is developed for the Eclipse IDE</a>
    
* <a href="Hybris-suite-problems---detail#ant">Hybris is using ANT build system</a>
    
## <a name="goals">Goals of the hybris maven plugin</a>
* <a href="Hybris-maven-plugins-goals---detail#package">The plugin should package every extension into an own archive file.</a>

* <a href="Hybris-maven-plugins-goals---detail#restructure">It should restructure the Hybris suite in that way that it can be imported, compiled and run with Maven.</a>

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