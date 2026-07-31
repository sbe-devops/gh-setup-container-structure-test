# gh-setup-container-structure-test

Installs a pinned [container-structure-test](https://github.com/GoogleContainerTools/container-structure-test)
release and **verifies the download before installing it**. Fails closed when verification
isn't possible.

```yaml
- uses: sbe-devops/gh-setup-container-structure-test@v0.1.0
  with:
    version: "1.22.1"
```

| Input | Default | Description |
|---|---|---|
| `version` | `1.22.1` | Release to install, no leading `v` |
| `expected-sha256` | `""` | Pin the platform binary's digest; checked *instead of* upstream `checksums.txt` |

This project publishes **bare binaries** rather than archives, so the download is verified and
installed directly with nothing to extract.

## What the verification does and does not prove

`checksums.txt` ships from the **same release** as the binary — it proves **integrity**, not
**provenance**. Use `expected-sha256` to pin the digest in your own repo for the stronger
guarantee.
