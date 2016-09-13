Welcome to the hybris-maven-plugin wiki!

# Overview
1. [Project description](description/description.md)
    1. [Problems with the Hybris suite](description/description.md#hybris_problems)
    2. [Goals of the Hybris Maven Plugin](description/description.md#goals)
    3. [Current status](description/description.md#status)
    4. [TODOs](description/description.md#todo)

2. [The build process](build-process/build-process.md)
    1. Scan the Hybris suite and generate a list of all its extensions and determine version of the Hybris suite
    2. Restructure extensions with all necessary files into a Maven extension in a temporary folder
    3. Restructure Hybris platform into the temporary folder
    4. Call the Hybris code generator for building the database model]
    5. Deploy generated JAR and WAR files to target system and run it

3. Running the hybris suite
    1. [Running web extensions with Maven Tomcat7 plugin](running-web-extensions-with-maven-tomcat7-plugin.md)