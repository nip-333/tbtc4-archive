# tbtc4-archive

Bitcoin Testnet4 block header archive for [NIP-333](https://nip-333.github.io).

## Contents

- `tbtc4.archive.bin` — All completed epochs (immutable, grows each epoch)
- `tbtc4.archive.bin.sha256` — SHA256 checksum

## Format

Raw binary, 80 bytes per header, concatenated in ascending order from block 0.

## Download

```
https://nip-333.github.io/tbtc4-archive/tbtc4.archive.bin
```

## Links

- [NIP-333 Specification](https://nip-333.github.io/spec/)
- [tbtc4-current](https://github.com/nip-333/tbtc4-current) — Current epoch headers
