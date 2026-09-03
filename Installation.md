# Installation

```bash
go install github.com/telebroad/fastfind/cmd/fastfind@latest
```

That puts `fastfind` in `$(go env GOPATH)/bin`. On Windows that is
`%USERPROFILE%\go\bin`, which the Go installer already adds to `PATH`.

Check it:

```bash
fastfind -h
```

## From source

```bash
git clone https://github.com/telebroad/fastfind
cd fastfind
go build -o fastfind ./cmd/fastfind   # fastfind.exe on Windows
```

## Upgrading

```bash
go install github.com/telebroad/fastfind/cmd/fastfind@latest
```

`@latest` re-resolves every time, so this both installs and upgrades.

## Requirements

Go 1.26 or newer. The `go.mod` floor is deliberately kept below the newest
release so fewer people are blocked from installing it.

## Platforms

Windows, Linux and macOS, on amd64 and arm64. CI runs the test suite on all
three. The reparse-point handling is Windows-specific and falls back to Go's own
symlink check elsewhere; the MFT reader is Windows-and-NTFS only, by nature.

## Building for another platform

```bash
GOOS=linux  GOARCH=amd64 go build -o fastfind      ./cmd/fastfind
GOOS=darwin GOARCH=arm64 go build -o fastfind-mac  ./cmd/fastfind
GOOS=windows GOARCH=amd64 go build -o fastfind.exe  ./cmd/fastfind
```
