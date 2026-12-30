# hand-kit-rs

Well-tested JSON that runs in milliseconds.

## Why

Most tools in this space are large and pull in a lot of dependencies. This one does the common case and nothing else.

## Features

- Recursive mode available with a flag
- Colored output when the terminal supports it
- Works with Python 3.9+
- Well documented and tested

## Getting started

```bash
go install github.com//zero-digest-go@latest
```

## Usage

```go
$ zero-digest-go --since 2026-01-01 --format json
```

## Roadmap

- Publish prebuilt binaries
- Improve error messages for common mistakes
- Add more examples to the README
- Add shell completions

## License

MIT
