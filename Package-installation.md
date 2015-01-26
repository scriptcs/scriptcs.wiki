scriptcs integrates tightly with NuGet packages. This page describes how to install and use NuGet packages with scriptcs.

## Using `scriptcs -install`

You can install packages directly from the scriptcs CLI. This will pull the relevant packages from NuGet, and install them in the `packages` folder.

Once the packages are installed, you can simply start using them in your script code directly (just import the namespaces - no additional bootstraping or DLL referencing is needed).

The `install` command will also create a `packages.config` file if you don't have one - so that you can easily redistribute your script (without having to copy the package binaries).

 - `scriptcs -install {package name}` will install the desired package from NuGet. 
 	
	For example: 

		scriptcs -install ServiceStack

 - if you want to install any prerelease packages, you have to include `-pre` switch

	For example: 

		scriptcs -install ScriptCs.Metrics 0.8.0.1-beta -pre

 - `scriptcs -install` (without package name) will look for the `packages.config` file located in the current execution directory, and install all the packages specified there. You only need to specify **top level** packages.

For example, you might create the following `packages.config`:

	<?xml version="1.0" encoding="utf-8"?>
	<packages>
  		<package id="Nancy.Hosting.Self" version="0.16.1" targetFramework="net40" />
  		<package id="Nancy.Bootstrappers.Autofac" version="0.16.1" targetFramework="net40" />
  		<package id="Autofac" version="2.6.3.862" targetFramework="net40" />
	</packages>

And then just call:

    scriptcs -install

As a result, all packages specified in the `packages.config`, including all dependencies, will be downloaded and installed in the `packages` folder. 

At this point, you might ask which package feeds will `scriptcs -install` use? 

We rely on the regular [NuGet.config convention](http://docs.nuget.org/docs/reference/nuget-config-file). Here's the order of precedence when locating this file:

 1. Local `NuGet.config` in the script folder. This is especially useful if, for a given script app, you want to pull something from private feed or if you are testing local packages from your own hard disk.

 2. Main `NuGet.config` from `%APPDATA%\NuGet\`. If you use Visual Studio, this is the same file that VS Package Manager uses, so if you have pre-configured any feeds there, scriptcs will actually pick them up.

 3. If there is no `NuGet.config` at your machine (i.e. you've never used `nuget.exe`), we'll default to official [Nuget package source](https://nuget.org/api/v2/)

Because of that, scriptcs will also use your local NuGet cache.

## Using `nuget install`

If you prefer using `nuget.exe`, you can do that too. You should instruct it to install packages into `packages` folder relative to your script.

For example:

	nuget.exe install -o packages ServiceStack

If you don't want to to install by packages name, but rather by using `packages.config`, that's obviously fine too - as long as the packages get installed into the `packages` folder. However, you should be aware that `nuget.exe` does not download dependencies when installing against `packages.config` (contrary to the built in `scriptcs -install`) - therefore, you need to specify all packages and their dependencies explicitly. 

For this reason, when you choose to use `packages.config`, we recommend you use `scriptcs -install` instead of `nuget.exe`.

## Generating packages.config

Having `packages.config` makes redistributing your script easy, as you only have to copy CSX files and `packages.config`, without worrying about moving the DLLs too. You can generate a `package.config` file based on the contents of your `packages` folder by calling:

	scriptcs -save

This is really handy when you installed packages using `nuget.exe`, or copied them from another project and have no `packages.config` for your script application. 

Now when you move your script to a different machine/client you can just run install again - against the `packages.config` file.