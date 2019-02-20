Welcome to the waflyctl wiki!

# Installation

## Binaries

Binaries for Linux, macOS and Windows are available at https://github.com/fastly/waflyctl/releases.

## Homebrew

Run:

```
brew install fastly/tap/waflyctl
```

Alternatively, to use unreleased code from the master branch:

```
brew install --HEAD fastly/tap/waflyctl
```

## From sources

Install Go (see https://golang.org/doc/install for details) and run:

```
go get -v github.com/fastly/waflyctl
```

# Requirements

* Have a service behind Fastly
* Have WAF enabled in the account
* Have a Fastly API token with edit privileges
* Copy https://github.com/fastly/waflyctl/blob/master/config_examples/waflyctl.toml.example to $HOME/waflyctl.toml