# scoop-bucket

[![Tests](https://github.com/erkamyaman/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/erkamyaman/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/erkamyaman/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/erkamyaman/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) bucket for [Rust Anything](https://github.com/erkamyaman/rust-anything).

```pwsh
scoop bucket add erkamyaman https://github.com/erkamyaman/scoop-bucket
scoop install erkamyaman/rust-anything
```

Update with `scoop update rust-anything`.

The manifest installs the prebuilt Windows x64 binary from the GitHub release and checks it against
the release's `SHA256SUMS`. The Excavator workflow checks for a new release every 4 hours and
updates `bucket/rust-anything.json` on its own.
