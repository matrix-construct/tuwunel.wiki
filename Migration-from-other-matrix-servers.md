## From `conduwuit`

The migration between `conduwuit` latest version (v0.5.0) and `tuwunel` v1.0.0 is straightforward: the binary should be replaced and the new server started, the database format is the same.

For now, only the binary is renamed from conduwuit to tuwunel on the main branch. The tags [0.5.0](https://github.com/matrix-construct/tuwunel/releases/tag/v0.5.0) and 0.4.7 are not renamed (still conduwuit) with no migration.

The environment variables prefixed with `CONDUIT` and `CONDUWUIT` are still accepted in addition to the new `TUWUNEL` prefix.

## From `Conduit`

It is [planned](https://github.com/matrix-construct/tuwunel/issues/41) but won't work on the diverged Conduit database (v13+).

## From `Synapse`

Not at the moment (and possibly in the near future).

## From `Dentdrite`

No.

## Downgrade

Downgrading paths are _not_ supported, for example going from v0.5.0 (conduwuit) to v0.4.7.
