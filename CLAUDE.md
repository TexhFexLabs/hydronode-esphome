# hydronode-esphome

ESPHome external component that sends signed readings to HydroNode and receives commands.

```bash
python -m unittest discover -s tests -v
esphome config tests/configs/<file>.yaml    # then: esphome compile
```

- `main` is live: configurations with `ref: main` pull it on the next build. Merge only what is ready for users.
  Releases are signed tags `vX.Y.Z` with an entry in `CHANGELOG.md`.
- The signature format is defined by the vectors in `hydronode-sdk/vectors/`. Values are float32, two decimals, rounded
  half up, the sign stays (also `-0.00`).
- Without a `commands:` block every command is confirmed as before. Keep that for existing configurations.
- CI builds sometimes fail with "Failed to download from all mirrors". Rerun the failed job.
- Commits are short, GPG-signed and without an AI trailer. Pull requests, merges and tags only when the maintainer asks.
