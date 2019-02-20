Welcome to the waflyctl wiki!

## Installing from sources

Install Go and run the following commands:

```
git clone https://github.com/fastly/waflyctl
cd waflyctl
go get github.com/BurntSushi/toml github.com/sethvargo/go-fastly/fastly \
	gopkg.in/alecthomas/kingpin.v2 gopkg.in/resty.v1
go install
```