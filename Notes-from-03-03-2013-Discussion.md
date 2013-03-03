Simplicity - don't try to reproduce VS, no need to RTFM
Agility
Having a platform for fast development / easily grow up

Acceptance criteria

1. I don't need to read a manual.
2. I don't need to install anything other than scriptcs
3. Very conscise and clear error handling
4. I can have a nuget package with scripts


Specific features

Includes  - #Load don't reinvent / be consistent - Filip

C# interactive window supports

Factor out scriptcs API - Justin

Script packs - Glenn
  Nuget script pack? Some tag or file that says it's a pack
  Script nuget package binding - I can have a nuget with scripts
  Host object contains property per script packs

Export to VS

Export to exe

Cache script syntax tree?

Sublime Text Plugin

MUST: 

Validate packages aganst package.config
If package is not present error
Only load present packages
Validate binaries in scripts (#r:) are all present, error if not.


Syntax tree analysis - 
  Are my script packs present?
  Are all my nuget packages present?

Not overly complex

Questions?


Won't do

Host Environments - PUNT!
ASP.NET on IIS?
MVC / Web Forms?
Create DLLS

Use cases

1. Prototype quickly
2. Write automation scripts i.e. like Ruby/Node
3. Intitialization
4. Extensions / Extending an app with Script




