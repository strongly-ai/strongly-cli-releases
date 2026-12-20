# strongly-cli-releases

Compiled releases of the Strongly CLI (binaries only). The CLI is proprietary
and its source is not published.

## Install

```bash
curl -fsSL https://www.strongly.ai/install.sh | sh        # macOS and Linux
brew install strongly-ai/tap/strongly                  # Homebrew
```

`install.sh` verifies the cosign signature of the release's `checksums.txt`
when cosign is installed (a signature that does not verify stops the install),
then checks the archive's SHA-256 against it.

## How a release is built

Every release is built by this repository's
[`.github/workflows/release.yml`](.github/workflows/release.yml) on `main`: it
checks the CLI's private source out at the release's tag, builds it with
GoReleaser, signs and notarizes the macOS binaries (Developer ID, team
`S4UBQ6K2XQ`), publishes the archives, an SPDX SBOM per archive and a
`checksums.txt` signed keyless with cosign (`checksums.txt.sigstore.json`), and
attests the build provenance of every archive and of `checksums.txt` with
GitHub's artifact attestations. The source is never published here.

## Verifying a release

Download `checksums.txt`, `checksums.txt.sigstore.json` and the archive you
want from the release into one folder, then check the signature (cosign 2.4 or
later):

```bash
cosign verify-blob \
  --certificate-identity "https://github.com/strongly-ai/strongly-cli-releases/.github/workflows/release.yml@refs/heads/main" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --bundle checksums.txt.sigstore.json \
  checksums.txt
```

It prints `Verified OK` only when `checksums.txt` was signed by this
repository's release workflow. Only then check the archive against it:

```bash
sha256sum --check --ignore-missing checksums.txt     # Linux
shasum -a 256 --check --ignore-missing checksums.txt # macOS
```

Check the archive's build provenance with the GitHub CLI:

```bash
gh attestation verify strongly_1.2.3_darwin_arm64.tar.gz --repo strongly-ai/strongly-cli-releases
```

On a Mac, the binary's Apple signature and notarization can be checked too:

```bash
codesign --verify --strict --verbose=2 strongly       # signature intact
codesign -dv --verbose=4 strongly 2>&1 | grep -E 'TeamIdentifier|Timestamp|flags'
spctl --assess --type install --verbose=4 strongly    # Gatekeeper: accepted, Notarized Developer ID
```

`TeamIdentifier` is `S4UBQ6K2XQ`, `flags` includes `runtime` (hardened
runtime) and there is a secure `Timestamp`.
