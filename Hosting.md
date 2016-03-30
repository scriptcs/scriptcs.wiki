You can host scriptcs within your own custom applications / and components whether they are running on .NET or Mono.

# Hosting sample
You can download a simple example illustrating how to host scriptcs within a console app [here](https://github.com/glennblock/scriptcs-hosting-example).

# Creating a custom Script Host
Within scriptcs your scripts can access ambient members like `Env` which are surfaced via the [`ScriptHost`](https://github.com/scriptcs/scriptcs/blob/dev/src/ScriptCs.Core/ScriptHost.cs) object. You can also create a custom script host which exposes additional members to scripts running in your custom hosted environment. For example you may want to add additional properties or members.

Here are the steps to create and register a custom host:

* Create a custom host class which derives from [`ScriptHost`](https://github.com/scriptcs/scriptcs/blob/dev/src/ScriptCs.Core/ScriptHost.cs). Add whatever properties or methods you'd like to this object. They will project into the scripting environment as ambient members similar to `Env`.
* Create a custom [`ScriptHostFactory`](https://github.com/scriptcs/scriptcs/blob/dev/src/ScriptCs.Core/ScriptHostFactory.cs) which returns your host. 
* Register this factory using the [`ScriptCsServicesBuilder.ScriptHostFactory<T>()`](https://github.com/scriptcs/scriptcs/blob/dev/src/ScriptCs.Hosting/ServiceOverrides.cs#L27) method where T is your factory. Do this before calling `Build` on the builder.

That should be it. Within your scripts / the REPL (if you are hosting the REPL) you should be able to access the new members.

# Projects
There are several projects which leverage scriptcs hosting in the box.
* [scriptcs-rebus](https://github.com/scriptcs-contrib/scriptcs-rebus) uses the scriptcs [hosting layer](https://github.com/scriptcs-contrib/scriptcs-rebus/blob/master/src/ScriptCs.Rebus.Hosting/ScriptExecutor.cs) to allow executing scripts that are sent as message payloads. This post illustrates how [@madstt] (https://twitter.com/madstt) used the hosting library within the `ScriptCs.Rebus` package.
* [Glimpse.ScriptCs](https://github.com/filipw/Glimpse.ScriptCs) uses the scriptcs [hosting layer] (https://github.com/filipw/Glimpse.ScriptCs/blob/master/Glimpse.ScriptCs/ScriptCsHost.cs) to execute scripts within Glimpse. This [post](http://www.strathweb.com/2013/10/extend-glimpse-fly-scriptcs-code-execution-tab-glimpse/) discusses the approach.
* [samples-scriptcs-webhost](https://github.com/filipw/sample-scriptcs-webhost) illustrates a sample API which accepts a script in the payload and executes it. It introduces a [`ScriptController`](https://github.com/filipw/sample-scriptcs-webhost/blob/master/ScriptCsWebHost/Controllers/ScriptController.cs) which invokes scriptcs.
* [scriptcs-owin-host-iis](https://github.com/scriptcs-contrib/scriptcs-owin-host-iis) uses scriptcs for allowing authoring of OWIN applications as scripts. These apps can also be hosted on IIS using Helios.
