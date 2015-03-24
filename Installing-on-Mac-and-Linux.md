_Currently this applies only to the dev branch until our next official release_

scriptcs now works on Mono running on Windows, Mac or Linux!

## Building scriptcs from the command line

* Clone the scriptcs repo: `git clone https://github.com/scriptcs/scriptcs`
* Change to the `scriptcs` folder where the repo was cloned to.
* Checkout the dev branch: `git checkout dev`
* To make the build script executable: `chmod +x build.sh` (_if that fails prefix the command with `sudo`_)
* Run the build script: `sudo ./build.sh`. 

## Building scriptcs from Xamarin Studio / Mono Develop

* Clone the scriptcs repo: `git clone https://github.com/scriptcs/scriptcs`
* Checkout the dev branch: `git checkout dev`
* If you are using Xamarin Studio / Mono Develop pre 5.0, install the [Nuget Addin] (https://github.com/mrward/monodevelop-nuget-addin): 
* Open scriptcs.sln in your IDE.
* Enable package restore
* Build the solution.

## Installing scriptcs binaries

* Download the latest scriptcs build from the scriptcs nightly [feed] ( https://www.myget.org/gallery/scriptcsnightly)
* Go to the folder where the file was downloaded ie `cd ~/Downloads` on Mac
* `mkdir scriptcs`
* `cd scriptcs`
* `tar -xf ../scriptcs*.nupkg`
* Copy all the files in the `./tools/scriptcs` folder to your scriptcs installation folder. For example, to copy it to a new `scriptcs` folder in the root go `cp -rf ./tools/scriptcs ~`

## Running scriptcs from bash
To run scriptcs you must use the mono command, i.e. `mono scriptcs.exe start.csx`. 

For convenience, add an alias in your `~/.bash_profile` for easily running scriptcs i.e:

```bash
alias scriptcs='mono ~/scriptcs/scriptcs.exe'
```

Replace `~/scriptcs` in the snippet with the location of the binaries. Close and re-open your bash terminal and now you can run scriptcs directly:

```bash
scriptcs start.csx
```

## Install with Homebrew (OSX)
You can install using Homebrew

```bash
brew install scriptcs
```
