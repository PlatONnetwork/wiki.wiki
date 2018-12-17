
Follow the appropriate link below to find installation instructions for your platform.
+ Installation Instructions for Linux/Unix
  - [Ubuntu](#install-on-ubuntu)
  - Arch
  - FreeBSD
+ [Installation Instructions for Windows](#install-on-windows)
+ Usage instructions for Docker 
 
## <a name="install-on-ubuntu"></a>Installing on Ubuntu
The Ubuntu runtime environment needs to meet the following requirements:
- System version: `Ubuntu 16.04.1 above`
- go language development kit: `go(1.7+)`

First check if the go language development kit is installed.
```
$ go version
```
If the prompt is empty, it means that go is not installed. If so, install it with the command below:
```
$ sudo apt-get install golang
```
Verify that `golang` was installed successfully:
```
$ go version
Go version go1.6.2 linux/amd64
```
If the go version is lower than 1.7, execute the `sudo apt-get upgrade golang` command to upgrade.

There are three installation methods on Ubuntu.

### Installing official binary 
Ubuntu version of PlatON have been pre-built and can be downloaded [here](https://github.com/PlatONnetwork/PlatON-Go/releases/download/Baleyworld_v0.1.0/platon-linux-amd64). No setup required.

### Installing using PPA
Todo.

### Installing from source
The Ubuntu build environment needs to meet the following requirements:
- System version: `Ubuntu 16.04.1 above`
- Compiler: `gcc(4.8.0+)`
- go language development kit: `go(1.7+)`

The PlatON compilation and installation process is as follows:

1. Upgrade gcc:
```
$ gcc --version
```
If the gcc version is lower than 4.8.0, you need to upgrade it:
```
$ sudo apt-get update
$ sudo apt-get upgrade gcc
```

2. Clone `platon` source code from the official repository:
```
$ git clone git@github.com:PlatONnetwork/PlatON-Go.git
```

4. Execute the following commands to compile the `platon` executable:

```shell
$ cd PlatON-Go
$ find ./build -name "*.sh" -exec chmod u+x {} \;
$ make all
```
The compiled `platon` executable can be found under platon-go/build/bin.

## <a name="install-on-windows"></a>Installing on Windows
The Windows runtime environment needs to meet the following requirements:
- go language development kit: `go(1.7+)`
- mingw: `mingw(V6.0.0)`

Open the command prompt with administrator privileges. Install golang and mingw using Chocolatey. If you don't have Chocolatey, you can follow the instructions on [Chocolatey](https://chocolatey.org).

```
C:\Windows\system32> choco install golang
C:\Windows\system32> choco install mingw
```
Most of the software installed with the Chocolatey package manager use the default installation path, although some publishers override the default settings in their software. Installing these packages will modify the PATH environment variable. The final installation path can be found in PATH. After installation, please make sure that the installed version of Go is 1.7 (or higher).
```
$ go version
go version go1.11.4 windows/amd64
```

There are three installation methods on Windows.

### Installing official binary 
Windows version of PlatON have been pre-built and can be downloaded [here](https://github.com/PlatONnetwork/PlatON-Go/releases/download/Baleyworld_v0.1.0/platon-windows-amd64.exe). No setup required.

### Installing Chocolatey
Todo.

### Installing from source
The Windows build environment needs to meet the following requirements:
- git:`2.19.1`
- go language development kit: `go(1.11.1+)`
- mingw: `mingw(V6.0.0)`

The compilation process is as follows:

1. We use the Chocolatey package manager to install the required build tools. If you don't have Chocolatey, follow the instructions on [Chocolatey] (https://chocolatey.org).

2. Open a command prompt with administrator privileges and install git:
```
C:\Windows\system32> choco install git
```
Most of the software installed with the Chocolatey package manager use the default installation path, although some publishers override the default settings in their software. Installing these packages will modify the PATH environment variable. The final installation path can be found in PATH. 

3. Set up Go workspace:

Run the following steps in a new prompt without administrator privileges. If your Go workspace is *%USERPROFILE%*, skip to step 4:
```
C:\Users\PlatON> set "GOPATH=%USERPROFILE%"
C:\Users\PlatON> set "Path=%USERPROFILE%\bin;%Path%"
C:\Users\PlatON> setx GOPATH "%GOPATH%"
C:\Users\PlatON> setx Path "%Path%"
```

If you see the following warning message as a result of above command, it means the `setx` command truncated Path/GOPATH:
```
WARNING: The data being saved is truncated to 1024 characters.
```

If this happens, abort and make more room in Path and try again.

4. Get `platon` source code:
```
C:\Users\PlatON> git clone git@github.com:PlatONnetwork/PlatON-Go.git
C:\Users\PlatON> cd PlatON-Go
```

5. Start building:

The command to compile `platon` is:
```
C:\Users\PlatON\platon-go> go install -v ./cmd/platon
```

The generated `platon` executable can be found under %GOPATH%\bin.