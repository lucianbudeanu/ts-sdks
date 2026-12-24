---
'@mysten/sui': patch
---

`MultiSigPublicKey` now validates the weights and the threshold as BCS encoded them when the key is
built from a struct. Values that are not numbers, such as weights read from JSON as strings or a
missing weight or threshold, can no longer skip the `Invalid weight`, `Invalid threshold` and
`Unreachable threshold` checks.
