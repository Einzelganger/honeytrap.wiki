## Contribute
You can help out the project by means of expanding the documentation or using programming skills. The core of Honeytrap is written in the [Go](https://golang.org) programming language.  

### Setup your Honeytrap GitHub Repository

Fork Honeytrap upstream source repository to your own personal repository. Copy the URL for Honeytrap from your personal GitHub repo (you will need it for the git clone command below).

```sh
$ mkdir -p $GOPATH/src/github.com/honeytrap/honeytrap
$ cd $GOPATH/src/github.com/honeytrap/honeytrap
$ git clone <paste saved URL for personal forked honeytrap repo>
$ cd honeytrap/honeytrap
```

###  Developer Guidelines
``Honeytrap`` community welcomes your contribution. To make the process as seamless as possible, we ask for the following:
* Go ahead and fork the project and make your changes. We encourage pull requests to discuss code changes.
    - Fork it
    - Create your feature branch (git checkout -b my-new-feature)
    - Commit your changes (git commit -am 'Add some feature')
    - Push to the branch (git push origin my-new-feature)
    - Create new Pull Request

* If you have additional dependencies for ``Honeytrap``, ``Honeytrap`` manages its dependencies using [govendor](https://github.com/kardianos/govendor):
    - Run `go get foo/bar`.
    - Edit your code to import foo/bar.
    - Run `make pkg-add PKG=foo/bar` from the top-level directory.

* If you have dependencies for ``Honeytrap`` which needs to be removed:
    - Edit your code to not import foo/bar.
    - Run `make pkg-remove PKG=foo/bar` from top-level directory.

* When you're ready to create a pull request, be sure to:
    - Have test cases for the new code. If you have questions about how to do it, please ask in your pull request.
    - Run `make verifiers`
    - Squash your commits into a single commit. `git rebase -i`. It's okay to force-update your pull request.
    - Make sure `go test -race ./...` and `go build` completes.

* Read [Effective Go](https://github.com/golang/go/wiki/CodeReviewComments) article from Golang project.
    - `Honeytrap` project fully conforms to Golang style.
    - If you found offending code, please feel free to send a pull request.

