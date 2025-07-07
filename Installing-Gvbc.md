There are several ways to install Gvbc, including via a package manager, downloading a pre-built bundle, running as a docker container or building from downloaded source code. On this page the various installation options are explained for several major operating systems. Users prioritizing ease of installation should choose to use a package manager or prebuilt bundle. Users prioritizing customization should build from source. It is important to run the latest version of Gvbc because each release includes bugfixes and improvements over the previous versions. The stable releases are recommended for most users because they have been fully tested. A list of stable releases can be found [here](https://github.com/virbicoin/go-virbicoin/releases). Instructions for updating existing Gvbc installations are also provided in each section.
## Build from source code
### Linux and Mac
The `go-virbicoin` repository should be cloned locally. Then, the command make gvbc configures everything for a temporary build and cleans up afterwards. This method of building only works on UNIX-like operating systems, and a Go installation is still required.
```
git clone https://github.com/virbicoin/go-virbicoin.git
cd go-virbicoin
make gvbc
```
These commands create a Gvbc executable file in the `go-virbicoin/build/bin` folder that can be moved and run from another directory if required. The binary is standalone and doesn't require any additional files.

To update an existing Gvbc installation simply stop the node, navigate to the project root directory and pull the latest version from the Gvbc GitHub repository. then rebuild and restart the node.
```
cd go-virbicoin
git pull
make gvbc
```
### Windows
The Chocolatey package manager provides an easy way to install the required build tools. Chocolatey can be installed by following these [instructions](https://chocolatey.org/). Then, to install the build tool the following commands can be run in an Administrator command prompt:
```
C:\Windows\system32> choco install git
C:\Windows\system32> choco install golang
C:\Windows\system32> choco install mingw
```
Installing these packages sets up the path environment variables. To get the new path a new command prompt must be opened. To install Gvbc, a Go workspace directory must first be created, then the Gvbc source code can be created and built.
```
C:\Users\xxx> mkdir src\github.com\virbicoin
C:\Users\xxx> git clone https://github.com/virbicoin/go-virbicoin src\github.com\virbicoin\go-virbicoin
C:\Users\xxx> cd src\github.com\virbicoin\go-virbicoin
C:\Users\xxx\src\github.com\virbicoin\go-virbicoin> go get -u -v golang.org/x/net/context
C:\Users\xxx\src\github.com\virbicoin\go-virbicoin> go install -v ./cmd/...
```
### FreeBSD
To build Gvbc from source code on FreeBSD, the Gvbc GitHub repository can be cloned into a local directory.
```
git clone https://github.com/virbicoin/go-virbicoin
```
Then, the Go compiler can be used to build Gvbc:
```
pkg install go
```
If the Go version currently installed is >= 1.5, Gvbc can be built using the following command:
```
cd go-virbicoin
make gvbc
```
If the installed Go version is < 1.5 (quarterly packages, for example), the following command can be used instead:
```
cd go-virbicoin
CC=clang make gvbc
```
To start the node, the following command can be run:
```
build/bin/gvbc
```
Additionally all the developer tools provided with Gvbc (`clef`, `devp2p`, `abigen`, `bootnode`, `evm` and `rlpdump`) can be compiled by running `make all`. More information about these tools can be found [here](https://github.com/virbicoin/go-virbicoin#executables).

To build a stable release, e.g. v1.9.26, the command git checkout v1.9.26 retrieves that specific version. Executing that command before running `make gvbc` switches Gvbc to a stable branch.