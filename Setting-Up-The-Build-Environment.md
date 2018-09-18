Make sure you have golang installed. You can get it from the [Go website](https://golang.org/dl/)

Now, set your ``$GOPATH`` and update your ``$PATH`` variables. Do this by adding the following lines to your ``~/.bash_profile``:

```sh
# GOPATH can be any location of your choosing
export GOPATH=~/go
export PATH=$PATH:$GOPATH/bin
```

Then update your current shell with this configuration:

```
$ source ~/.bash_profile
```

You can get clone Mercury into your workspace, and then navigate there by running:

```
$ go get github.com/fabiocolacio/mercury
$ cd $GOPATH/src/github.com/fabiocolacio/mercury
```