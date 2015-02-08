# Overview
One of the key features of scripts today is that it allows you to author [Script Packs] (https://github.com/scriptcs/scriptcs/wiki/Script-Packs). These are reusable bits of functionality distributed vai NuGet that generally are used to wrap existing libraries and frameworks and make them easier to consume from script. Script Packs offer the ability to ingest namespaces and references into the consuming script dynamically. They can also offer a more script-friendly API that automatically handles redundant plumbing code which is generally handled by an IDE.

The biggest downside of script packs is the authoring. Script packs today are .NET assemblies, this means you have to open an IDE, create a C# project, and then implement a bunch of interfaces in order to create your pack. This adds significant complexity as compared to the simplicity of writing a scriptcs "app" i.e. a set of csx scripts and a packages.config

# Proposal
Offer an experience for authoring script packs as scripts:

* The experience should be as close as possible to authoring a scriptcs "app" today with one significant difference is that the script is designed to be directly consumed by an app and it offers an API. 
* It should be far simpler than authoring script packs today:
 * No csproj is required, only scripts 
 * No need to implement an `IScriptPack` or `IScriptPackContext`


