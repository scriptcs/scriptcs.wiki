Script Packs allow you to bootstrap the environment for new scripts, further reducing the amount of code necessary to take advantage of your favorite C# frameworks.

To use a script pack, install it from NuGet and use the scriptcs `Require<T>` mechanism to import it into your script. E.g.

1. Create a folder: `mkdir scriptpacks101`
1. Navigate to the folder: `cd scriptpacks101`
1. Install the ScriptCs.Adder script pack: `scriptcs -install ScriptCs.Adder`
1. Create a script and save it as `adder.csx`:

        var adder = Require<Adder>();
        var answer = adder.Add(1, 2);
        Console.WriteLine(answer);
1. Execute your script: `scriptcs adder.csx`

For more script packs, see the [[Script Packs master list ]].

For information about authoring script packs, see [[https://github.com/scriptcs/scriptcs/wiki/Authoring-script-packs]].