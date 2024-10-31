# Installing Gvbc
Last edited on May 24, 2024

There are several ways to install Gvbc, including via a package manager, downloading a pre-built bundle, running as a docker container or building from downloaded source code. On this page the various installation options are explained for several major operating systems. Users prioritizing ease of installation should choose to use a package manager or prebuilt bundle. Users prioritizing customization should build from source. It is important to run the latest version of Gvbc because each release includes bugfixes and improvements over the previous versions. The stable releases are recommended for most users because they have been fully tested. A list of stable releases can be found [here](https://github.com/emerauda/go-virbicoin/releases). Instructions for updating existing Gvbc installations are also provided in each section.

## Package managers
### MacOS via Homebrew
The easiest way to install go-virbicoin is to use the Gvbc Homebrew tap. The first step is to check that Homebrew is installed. The following command should return a version number.
```
brew -v
```
If a version number is returned, then Homebrew is installed. If not, Homebrew can be installed by following the instructions [here](https://brew.sh/). With Homebrew installed, the following commands add the Gvbc tap and install Gvbc:
```
brew tap emerauda/virbicoin
brew install virbicoin
```
The previous command installs the latest stable release. Developers that wish to install the most up-to-date version can install the Gvbc repository's master branch by adding the `--devel` parameter to the install command:
```
brew install virbicoin --devel
```
These commands install the core Gvbc software and the following developer tools: `clef`, `devp2p`, `abigen`, `bootnode`, `evm`, and `rlpdump`. The binaries for each of these tools are saved in `/usr/local/bin/`. The full list of command line options can be viewed [here](https://github.com/emerauda/go-virbicoin/wiki/Command-Line-Options) or in the terminal by running `gvbc --help`.

Updating an existing Gvbc installation to the latest version can be achieved by stopping the node and running the following commands:
```
brew update
brew upgrade
brew reinstall virbicoin
```
When the node is started again, Gvbc will automatically use all the data from the previous version and sync the blocks that were missed while the node was offline.

### Ubuntu via PPAs
The easiest way to install Gvbc on Ubuntu-based distributions is with the built-in launchpad PPAs (Personal Package Archives). A single PPA repository is provided, containing stable and development releases for Ubuntu versions `xenial`, `trusty`, `impish`, `focal`, `bionic`.

The following command enables the launchpad repository:
```
sudo add-apt-repository -y ppa:emerauda/go-virbicoin
```
Then, to install the stable version of go-virbicoin:
```
sudo apt-get update
sudo apt-get install virbicoin
```
Or, alternatively the develop version:
```
sudo apt-get update
sudo apt-get install virbicoin-unstable
```
These commands install the core Gvbc software and the following developer tools: `clef`, `devp2p`, `abigen`, `bootnode`, `evm` and `rlpdump`. The binaries for each of these tools are saved in `/usr/local/bin/`. The full list of command line options can be viewed [here](https://github.com/emerauda/go-virbicoin/wiki/Command-Line-Options) or in the terminal by running `gvbc --help`.

Updating an existing Gvbc installation to the latest version can be achieved by stopping the node and running the following commands:
```
sudo apt-get update
sudo apt-get install virbicoin
sudo apt-get upgrade gvbc
```
When the node is started again, Gvbc will automatically use all the data from the previous version and sync the blocks that were missed while the node was offline.

### Windows
The easiest way to install Gvbc is to download a pre-compiled binary from the [downloads](https://github.com/emerauda/go-virbicoin/releases) page. The page provides an installer as well as a zip file containing the Gvbc source code. The install wizard offers the user the option to install Gvbc, or Gvbc and the developer tools. The installer adds `gvbc` to the system's `PATH` automatically. The zip file contains the command `.exe` files that can be run from the command prompt. The full list of command line options can be viewed [here](https://github.com/emerauda/go-virbicoin/wiki/Command-Line-Options) or in the terminal by running `gvbc --help`.

Updating an existing Gvbc installation can be achieved by stopping the node, downloading and installing the latest version following the instructions above. When the node is started again, Gvbc will automatically use all the data from the previous version and sync the blocks that were missed while the node was offline.

### FreeBSD via pkg
Gvbc can be installed on FreeBSD using the package manager `pkg`. The following command downloads and installs Gvbc:
```
pkg install go-virbicoin
```
These commands install the core Gvbc software and the following developer tools: `clef`, `devp2p`, `abigen`, `bootnode`, `evm`, `rlpdump` and `puppeth`.

The full list of command line options can be viewed [here](https://github.com/emerauda/go-virbicoin/wiki/Command-Line-Options) or in the terminal by running `gvbc --help`.

Updating an existing Gvbc installation to the latest version can be achieved by stopping the node and running the following commands:
```
pkg upgrade
```
When the node is started again, Gvbc will automatically use all the data from the previous version and sync the blocks that were missed while the node was offline.

### FreeBSD via ports
Installing Gvbc using ports, simply requires navigating to the net-p2p/go-virbicoin ports directory and running make install as root:
```
cd /usr/ports/net-p2p/go-virbicoin
make install
```
These commands install the core Gvbc software and the following developer tools: `clef`, `devp2p`, `abigen`, `bootnode`, `evm`, `rlpdump` and `puppeth`. The binaries for each of these tools are saved in /usr/local/bin/.

The full list of command line options can be viewed [here](https://github.com/emerauda/go-virbicoin/wiki/Command-Line-Options) or in the terminal by running `gvbc --help`.

Updating an existing Gvbc installation can be achieved by stopping the node and running the following command:
```
portsnap fetch
```
When the node is started again, Gvbc will automatically use all the data from the previous version and sync the blocks that were missed while the node was offline.

### Arch Linux via pacman
The Gvbc package is available from the [community repo](https://www.archlinux.org/packages/community/x86_64/gvbc/). It can be installed by running:
```
pacman -S gvbc
```
These commands install the core Gvbc software and the following developer tools: `clef`, `devp2p`, `abigen`, `bootnode`, `evm`, `rlpdump` and `puppeth`. The binaries for each of these tools are saved in `/usr/bin/`.

The full list of command line options can be viewed [here](https://github.com/emerauda/go-virbicoin/wiki/Command-Line-Options) or in the terminal by running `gvbc --help`.

Updating an existing Gvbc installation can be achieved by stopping the node and running the following command:
```
sudo pacman -Sy
```
When the node is started again, Gvbc will automatically use all the data from the previous version and sync the blocks that were missed while the node was offline.

## Standalone bundle
Stable releases and development builds are provided as standalone bundles. These are useful for users who: a) wish to install a specific version of Gvbc (e.g., for reproducible environments); b) wish to install on machines without internet access (e.g. air-gapped computers); or c) wish to avoid automatic updates and instead prefer to manually install software.

The following standalone bundles are available:

- 32bit, 64bit, ARMv5, ARMv6, ARMv7 and ARM64 archives (`.tar.gz`) on Linux
- 64bit archives (`.tar.gz`) on macOS
- 32bit and 64bit archives (`.zip`) and installers (`.exe`) on Windows
Some archives contain only Gvbc, while other archives containing Gvbc and the various developer tools (`clef`, `devp2p`, `abigen`, `bootnode`, `evm` and `rlpdump`). More information about these executables is available at the [README](https://github.com/emerauda/go-virbicoin#executables).

The standalone bundles can be downloaded from the [Gvbc Downloads](https://github.com/emerauda/go-virbicoin/releases) page. To update an existing installation, download and manually install the latest version.

## Docker container
A Docker image with recent snapshot builds from our `develop` branch is maintained on DockerHub to support users who prefer to run containerized processes. There are four different Docker images available for running the latest stable or development versions of Gvbc.

- `emerauda/client-go:latest` is the latest development version of Gvbc (default)
- `emerauda/client-go:stable` is the latest stable version of Gvbc
- `emerauda/client-go:{version}` is the stable version of Gvbc at a specific version number
- `emerauda/client-go:release-{version}` is the latest stable version of Gvbc at a specific version family
Pulling an image and starting a node is achieved by running these commands:
```
docker pull emerauda/client-go
docker run -it -p 28329:28329 emerauda/client-go
```
There are also four different Docker images for running the latest stable or development versions of miscellaneous VirBiCoin tools.

- `emerauda/client-go:alltools-latest` is the latest development version of the VirBiCoin tools
- `emerauda/client-go:alltools-stable` is the latest stable version of the VirBiCoin tools
- `emerauda/client-go:alltools-{version}` is the stable version of the VirBiCoin tools at a specific version number
- `emerauda/client-go:alltools-release-{version}` is the latest stable version of the VirBiCoin tools at a specific version family
The image has the following ports automatically exposed:

- `8329` TCP, used by the HTTP based JSON RPC API
- `8330` TCP, used by the WebSocket based JSON RPC API
- `8331` TCP, used by the GraphQL API
- `28329` TCP and UDP, used by the P2P protocol running the network
**Note**: if you are running an VirBiCoin client inside a Docker container, you should mount a data volume as the client's data directory (located at `/root/.virbicoin` inside the container) to ensure that downloaded data is preserved between restarts and/or container life-cycles.

Updating Gvbc to the latest version simply requires stopping the container, pulling the latest version from Docker and running it:
```
docker stop emerauda/client-go
docker pull emerauda/client-go:latest
docker run -it -p 28329:28329 emerauda/client-go
```

## Build from source code
### Linux and Mac
The `go-virbicoin` repository should be cloned locally. Then, the command make gvbc configures everything for a temporary build and cleans up afterwards. This method of building only works on UNIX-like operating systems, and a Go installation is still required.
```
git clone https://github.com/emerauda/go-virbicoin.git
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
Windows
The Chocolatey package manager provides an easy way to install the required build tools. Chocolatey can be installed by following these [instructions](https://chocolatey.org/). Then, to install the build tool the following commands can be run in an Administrator command prompt:
```
C:\Windows\system32> choco install git
C:\Windows\system32> choco install golang
C:\Windows\system32> choco install mingw
```
Installing these packages sets up the path environment variables. To get the new path a new command prompt must be opened. To install Gvbc, a Go workspace directory must first be created, then the Gvbc source code can be created and built.
```
C:\Users\xxx> mkdir src\github.com\virbicoin
C:\Users\xxx> git clone https://github.com/emerauda/go-virbicoin src\github.com\emerauda\go-virbicoin
C:\Users\xxx> cd src\github.com\emerauda\go-virbicoin
C:\Users\xxx\src\github.com\emerauda\go-virbicoin> go get -u -v golang.org/x/net/context
C:\Users\xxx\src\github.com\emerauda\go-virbicoin> go install -v ./cmd/...
```
### FreeBSD
To build Gvbc from source code on FreeBSD, the Gvbc GitHub repository can be cloned into a local directory.
```
git clone https://github.com/emerauda/go-virbicoin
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
Additionally all the developer tools provided with Gvbc (`clef`, `devp2p`, `abigen`, `bootnode`, `evm` and `rlpdump`) can be compiled by running `make all`. More information about these tools can be found [here](https://github.com/emerauda/go-virbicoin#executables).

To build a stable release, e.g. v1.9.26, the command git checkout v1.9.26 retrieves that specific version. Executing that command before running `make gvbc` switches Gvbc to a stable branch.