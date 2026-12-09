# Koloq package index

The official index of [Koloq](https://koloq.org) packages: the index `koloq` and `kqapp`
know by default. It is read over HTTPS, file by file, at <https://index.koloq.org/>, and
written to by pull request:

```sh
kqapp info  zlog
kqapp install zlog
koloq publish --pull-request --repo https://github.com/you/zlog --tag v1.4.0
```

## Layout

- `index.toml`: the index's name (`koloq`) and rules (`require-signature`: every built
  package is signed).
- one file per package, at a path made from its name (`he/ll/hello.toml`, as crates.io
  lays out its index), and `names`, the list of every package. Each file holds its owners,
  its signing keys and its versions, each with its public git source, commit and `kqsum2`
  checksum, and its built packages.

Packages are added by pull request (`koloq publish`); the checks run
`koloq index check`. Only packages with public sources and a licence are accepted.

## Rules

- A published version is never deleted, only yanked.
- The first publisher of a name becomes its owner; a new name, and a change of owners or
  signing keys, is reviewed by a person.
- Reserved: the standard library's module names, `std`, `koloq`, and names one edit away
  from an existing one unless a person accepts it.

## Automation

- `.github/workflows/check.yml`: on every pull request, `koloq index check --base <base>
  --verify-build` in two passes, everything downloaded first (`--fetch-only`), then the
  builds with no network at all (`--offline`, in an empty network namespace:
  `.github/scripts/offline.sh`), and the ownership check (`.github/scripts/owners.sh`);
  a new name, or a change of owners or signing keys, is flagged for a person. No secret,
  a read-only token, nothing of the pull request executed.
- `.github/workflows/mirror.yml`: after a merge, each new version's sources (`koloq index
  mirror-archive`) and built packages copied to this repository's releases (one per
  package), and named in `mirror` and `urls` (`.github/scripts/mirror.sh`, which also
  runs by hand with `gh` logged in).
- `.github/workflows/periodic.yml`: every Monday, `koloq index check --remote` (every URL
  downloaded and checksummed, the mirror included), its report kept; one issue per
  package with a problem, addressed to its owners, closed once fixed; after four weeks,
  an original URL that a mirror backs is removed from `urls` (`.github/scripts/report.sh`).

They run with the toolchain `.github/toolchain.env` names: the archive of the latest
published release of [koloq-lang/koloq](https://github.com/koloq-lang/koloq), and its
SHA-256. A new release changes that file, in a commit of the organisation. Changes to
`.github/` are pushed by the organisation, not by pull request (`index check` accepts only
the packages' files, `names` and `index.toml`).

Security: see [SECURITY.md](SECURITY.md).
