* Install [Atom](https://atom.io/)
* Install [Atom Runner](https://atom.io/packages/atom-runner)

    `apm install atom-runner`

* Install [C# highlighting](https://atom.io/packages/language-csharp)

    `apm install language-csharp`

* Associate csx files with scriptcs

    `atom`

    <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>

    `config`

    <kbd>Enter</kbd>

    ```
    'runner':
      'extensions':
        'csx': 'scriptcs'
    ```

    <kbd>Ctrl</kbd>+<kbd>S</kbd>

* Write script

    <kbd>Ctrl</kbd>+<kbd>N</kbd>

    `Console.WriteLine("Hello World!");`

    <kbd>Ctrl</kbd>+<kbd>S</kbd>

    `helloworld.csx`

* Run script

    (Mac) <kbd>Cmd+R</kbd>

    (Windows) <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>, `Run` (select 'Runner: Run'), <kbd>Enter</kbd>
