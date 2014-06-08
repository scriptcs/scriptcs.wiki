_Currently this applies only to the dev branch until our next official release_

scriptcs now works on Mono running on Windows, Mac or Linux!

## Building scriptcs from the command line

* Clone the scriptcs repo: `git clone https://github.com/glennblock/scriptcs`
* Checkout the dev branch: `git checkout dev`
* Change to the `scriptcs` folder where the repo was cloned to.
* Set permissions on the build script: `chmod 777 ./build.sh`
* Run the build script: `./build.sh`

## Building scriptcs from Xamarin Studio / Mono Develop

* Clone the scriptcs repo: `git clone https://github.com/glennblock/scriptcs`
* Checkout the dev branch: `git checkout dev`
* Open scriptcs.sln in your IDE.
* Enable package restore
* Build the solution.

## Installing scriptcs binaries

* Download the latest scriptcs build from the scriptcs nightly [feed] ( https://www.myget.org/gallery/scriptcsnightly)
* Go to the folder where the file was downloaded ie `cd ~/Downloads` on Mac
* `mkdir scriptcs`
* `tar ../scriptcs-*.nupkg
* Copy all the files in the ./tools/scriptcs folder to your scriptcs installation folder.

## Running scriptcs from bash
To run scriptcs you must use the mono command, i.e. `mono scriptcs.exe start.csx`. 

For easy execution, add an alias in you .bash_profile pointing for easily running scriptcs i.e. `alias scriptcs='mono ~/scriptcs/scriptcs.exe'` if the binaries are in a scriptcs folder.
