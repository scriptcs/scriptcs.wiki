* Install [Atom](https://atom.io/)
* Install [Atom Runner](https://atom.io/packages/atom-runner)

    `apm install atom-runner`

* Install [C# highlighting](https://atom.io/packages/language-csharp)

    `apm install language-csharp`

* Run atom, opening the config file

    `atom ~/.atom/config.cson`

* Associate csx files with scriptcs

    ```
    'runner':
      'extensions':
        'csx': 'scriptcs'
    ```

    <kbd>Ctrl</kbd>+<kbd>S</kbd>

    <kbd>Ctrl</kbd>+<kbd>W</kbd>

* New script

    <kbd>Ctrl</kbd>+<kbd>N</kbd>

    `helloworld.csx`

* Write code

    `Console.WriteLine("Hello World!");`

    <kbd>Ctrl</kbd>+<kbd>S</kbd>

* Run script

    (Mac) <kbd>Cmd+R</kbd>

    (Windows) <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>, `Run` (select 'Runner: Run'), <kbd>Enter</kbd>
