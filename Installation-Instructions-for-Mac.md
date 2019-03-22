## Building from source

### Building Used (command line client)

Clone the repository to a directory of your choosing:

```shell
git clone https://github.com/usechain/go-usechain.git
```

Building `used` requires the Go compiler:

```shell
brew install go
```

Finally, build the `used` program using the following command.
```shell
cd go-usechain
make used
```

If you see some errors related to header files of Mac OS system library, install XCode Command Line Tools, and try again.

```shell
xcode-select --install
```

You can now run `build/bin/used` to start your node.