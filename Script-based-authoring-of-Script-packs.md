# Overview
One of the key features of scripts today is that it allows you to author [Script Packs] (https://github.com/scriptcs/scriptcs/wiki/Script-Packs). These are reusable bits of functionality distributed via NuGet that generally are used to wrap existing libraries and frameworks and make them easier to consume from script. Script Packs offer the ability to ingest namespaces and references into the consuming script dynamically. They can also offer a more script-friendly API that automatically handles redundant plumbing code which is generally handled by an IDE. 

The biggest downside of Script Packs is the authoring. Script Packs today are .NET assemblies, this means you have to open an IDE, create a C# project, and then implement a bunch of interfaces in order to create your pack. This adds significant complexity as compared to the simplicity of writing a scriptcs "app" i.e. a set of csx scripts and a packages.config. It feels against the spirit of scriptcs in that sense.

If the experience is greatly simplified, we believe this will pave the way for the scriptcs ecosystem to really blossom.

# Proposal
Offer an experience for packaging reusable scripts as packages i.e. scripted script packs.

* The experience should be as close as possible to authoring a scriptcs "app" today with one significant difference is that the script is designed to be directly consumed by an app and it offers an API. 
* It should be far simpler than authoring Script Packs today:
 * No csproj is required, only scripts 
 * No need to implement an `IScriptPack` or `IScriptPackContext`
 * scripts can easily leverage other script packs whether authored as binaries or scripts
 * It should be much more approachable. If you can write a function in a csx, you can author a script pack.
* It should support the same execution guarantees as script packs do today
 * Functions are lazy / not executed until they are needed
 * Functions are isolated / do not conflict with similarly named functions in other script packs

# Example
A developer wants to implement a Calculator script pack. It offers functions like Add, Subtract, Multiply and Divide.

She authors the following script:

```csharp```
//CalculatorPack.csx
public double Add(double a, double b) {
  ...
}

public double Subtract(double a, double b) {
  ...
}

public double Multiple(double a, double b) {
  ...
}

public double Divide(double a, double b) {
  ...
}

```

She tests out her script 

 


