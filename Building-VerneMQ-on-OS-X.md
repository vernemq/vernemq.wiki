### For all the OSX versions

If you haven't done so, install Xcode Command Line Tools (`xcode-select --install`) and [Homebrew](http://brew.sh/). Then:

```sh
brew install openssl
brew link openssl
```

### Collecting procedures for building VerneMQ on different versions of OS X

**10.14+**

When running Mojave or higher (10.14+) you will encounter issues compiling the **leveldb** package due to newer _clang_ not having all the required headers. To fix this one can:

1. Verify your clang version with `clang --version`
1. Log in to https://developer.apple.com/downloads/
1. Download an earlier version of Xcode CLT (Command Line Tools) [Tested with 9.4.1 and works](https://download.developer.apple.com/Developer_Tools/Command_Line_Tools_macOS_10.13_for_Xcode_9.4.1/Command_Line_Tools_macOS_10.13_for_Xcode_9.4.1.dmg)
1. Install CLT
1. Run sudo xcode-select --switch /Library/Developer/CommandLineTools
1. Verify that clang has been downgraded via `clang --version`

### Compiling

*Note:* For some reason compiling in OSX only works with sudo:

```sh
sudo make rel
```

Alternatively, on the two compilation steps which fail, rerun with `-flat_namespace -undefined suppress`.
