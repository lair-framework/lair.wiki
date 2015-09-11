Repositories should follow [semver](http://semver.org/) for versioning.

## Go
Go binaries should be built with the latest version of Go, [gox](https://github.com/mitchellh/gox) is the tool we use to build binaries for each operating system:
```
$ gox -osarch="windows/amd64 linux/amd64 darwin/amd64"
```