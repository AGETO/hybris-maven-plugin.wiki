Goals of the Hybris Maven Plugin 
* <a name="package"><b>The plugin should package every extension into an own archive file.<b>
    This will not only allow to build the hybris suite on a dedicated build server and to deploy it to the target system
    when build is finished, it also will make recompiling the whole Hybris suite redundant, if you changed only a few
    extensions, because you only have to recompile the affected packages.</a>

* <a name="restructure"><b>It should restructure the hybris suite in that way that it can be imported, compiled and run with maven.</b>
    </a>