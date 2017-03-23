Assuming that you want to install go libraries and binaries in ~/golang/go (but you can use other locations), please:

run in your shell (starting `terminal.app` or `iterm.app`)
```
mkdir -p ~/golang/go
```

and add the following lines to your shell configuration file which can be either of  `~/.bashrc` or  `~/.bash_profile` which sometimes includes `~/.profile`:
```
export GOROOT=$HOME/golang/go
export PATH=$PATH:$GOROOT/bin
```
