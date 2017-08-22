Before you actually start creating packages, I recommend you install the following program packages via Chocolatey. These programs will most likely turn out very helpful down the road. You won't need all of them right away and maybe never depending on what you're packaging, but they're good to have handy. Trust me on this, they're useful, install them now before you need them. You can install them manually or download the packages.config at the end to batch install them easily with "choco install packages.config -y"

These are what *I* use, though there are other comparable programs that will work just fine...
* [autohotkey.install](https://chocolatey.org/packages/autohotkey.install) - for the "hard" stuff
* [becyicongrabber](https://chocolatey.org/packages/becyicongrabber) - "borrow" icons from programs
* [elevate](https://chocolatey.org/packages/elevate) and/or [sudo](https://chocolatey.org/packages/Sudo) - when you forget to run as admin
* [innoextract](https://chocolatey.org/packages/innoextract) - extract files from packaged .EXEs
* [marker](https://chocolatey.org/packages/marker) - display/edit your markdown for package descriptions
* [notepad++](https://chocolatey.org/packages/notepadplusplus.install) - great programmer's text editor
* [uninstallview](https://chocolatey.org/packages/uninstallview) - shows uninstall commands for programs
* [ussf](https://chocolatey.org/packages/ussf) - tells you the silent install settings for many common installers
* [wget](https://chocolatey.org/packages/Wget) - to test your download links
* [winrar](https://chocolatey.org/packages/winrar) - extract self executing EXE files to get to the "real stuff"


Quick install to save you some typing:
Right click and save the link to download the file https://github.com/bcurran3/ChocolateyPackages/blob/master/_packagingtools_/packages.config