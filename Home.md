Welcome to the waflyctl wiki!

## Installing from sources

1. Install Go. See https://golang.org/doc/install for details.
2. Run the following commands:

```
git clone https://github.com/fastly/waflyctl
cd waflyctl
go get github.com/BurntSushi/toml github.com/sethvargo/go-fastly/fastly \
	gopkg.in/alecthomas/kingpin.v2 gopkg.in/resty.v1
go install
```