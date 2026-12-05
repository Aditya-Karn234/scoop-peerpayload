# scoop-peerpayload

[![Tests](https://github.com/Aditya-Karn234/scoop-peerpayload/actions/workflows/ci.yml/badge.svg)](https://github.com/Aditya-Karn234/scoop-peerpayload/actions/workflows/ci.yml) [![Excavator](https://github.com/Aditya-Karn234/scoop-peerpayload/actions/workflows/excavator.yml/badge.svg)](https://github.com/Aditya-Karn234/scoop-peerpayload/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) bucket for [PeerPayload Connect](https://aditya-karn234.github.io/PeerPayload/):
send files between your devices directly, encrypted end to end, no account.

## Install

```powershell
scoop bucket add peerpayload https://github.com/Aditya-Karn234/scoop-peerpayload
scoop install peerpayload/peerpayload-connect
```

No admin rights needed. Update with `scoop update peerpayload-connect`.

## How it stays current

The manifest installs the official Windows release from
[Aditya-Karn234/PeerPayload](https://github.com/Aditya-Karn234/PeerPayload/releases)
and checks it against the release's `SHA256SUMS.txt`. A daily workflow
(Excavator) picks up new `connect-v*` releases automatically.

Problems with the app itself: please report them in the
[main repository](https://github.com/Aditya-Karn234/PeerPayload/issues).
