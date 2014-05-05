#What is a Module?

A _Module_ is a unit of functionality that extends the scriptcs runtime itself. Modules have access to all the core service that scriptcs uses, they can modify existing services, replace them completely or introduce new services.

A few examples of the kinds of things you can do with modules:

* Introduce a new engine for executing scripts. The Roslyn, Mono and FSharp engines are all deployed as modules.
* Register custom line processors.
* Replace the existing FilePreProcessor with a derived one that does special parsing.
* Introduce a custom script host 
* Replace the File System with an alternative implementation, like one that can talk to Azure Blob Storage or S3.

#Installing Modules
Modules are installed via nuget as packages. Unlike script packs, these packages are stored in a global location as they apply to scriptcs itself rather than to a particular script. To install a module you use the `-install` and `-g` parameters on scriptcs. 

```
scriptcs -install -g mymodule
```



 

