# Build instructions for MacOS Sierra

1. Make sure, you have installed the latest [Go][1] version and set the Go environment variables: 
    - $GOPATH
    - $PATH=$PATH:$GOPATH/bin

    If this is the first time you use go, you might want to add them to your bash profile (```$HOME/.profile```) so that the variables get set automatically. For example:

    ```bash

    export GOPATH=$HOME/go
    export PATH=$PATH:$GOPATH/bin

    ```

2. Install [homebrew][2] packages:

    ```bash

    $ brew update
    $ brew install autoconf automake libtool pkg-config
    $ brew install hamlib

    ```
    Alternatively you might want to build the hamlib from source for support of newer rigs, since the homebrew package version is rather old. You can either build the sources of the [stable hamlib releases][3] or the [latest version from the git repository][4]. You can find instructions on how to build hamlib from source [here][4].


3. Download this repository

    ```bash

    $ go get -d github.com/dh1tw/gorigctl

    ```

4. Change into the repository's directory

    ```bash

    $ cd $GOPATH/src/github.com/dh1tw/gorigctl

    ```

4. Download and install go dependencies

    ```bash

    $ make install-deps

    ```

6. Build remoteAudio

    ```bash

    $ make build

    ```

7. Install remoteAudio on your Systems

    ```bash

    $ make install

    ```

[1]:https://golang.org/dl
[2]:https://brew.sh
[3]:https://sourceforge.net/projects/hamlib/files/hamlib
[4]:https://github.com/n0nb/hamlib