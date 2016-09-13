# Build process of the Hybris Maven plugin
When the Hybris Maven plugin builds the Hybris suite, following steps have 
to be done:
1. Scan the Hybris suite and generate a list of all its extensions and determine version of the Hybris suite
2. Restructure extensions with all necessary files into a Maven extension in a temporary folder
3. Restructure Hybris platform into the temporary folder
4. [Call the Hybris code generator for building the database binding](hybris-code-generation.md)
5. [Prepare web extensions for being run with Tomcat 7](prepare-web-extensions-for-maven-tomcat7-plugin.md)
6. Package all extensions
7. Deploy generated JAR and WAR files to target system and run it