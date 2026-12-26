# PINS - Void_Linux_Discover

| package | version | checksum |
| --- | --- | --- |
| discover | 6.8.4 | b6be40330dcdc09e84ff2597c443801a90f80c2a6ace0d23f7e1b6a7bc16c106 |

The checksum is the **source distfile** sha256 taken from the package
template (`srcpkgs/discover/template`, `checksum=`) — the pin on the build
input, not the digest of the built `.xbps`. Same convention as the cosmic
store repo's `PINS.md`.

The served index (`x86_64-repodata`) is signed with this store's own
repository signing key (RSA-4096, DER sha256
`4e40218a79784f0e4cc559b835c8e9f7585000d5b678177827a853a0937f17cf`). The key
is never committed — only the public fingerprint is pinned: in
`coordination/PINS.md` §8, and on the installer side in
`_discover_key_expected` (handoff §8 Q6).

## Served artifacts

Latest release **`stores-r15`** (2026-12-25):

| artifact | value |
| --- | --- |
| served package | `discover-6.8.4_21.x86_64.xbps` (1694590 B, `sha256 14b811845fb59c34f2151b4de779a91ed7ab87fbf454799daf4e0c12bab42cc3`) |
| package signature | `discover-6.8.4_21.x86_64.xbps.sig2` (`sha256 fe7a6c1155fb76c26ffbe6efa56a5c0b83e72d5af0bcd66d99a7bd918ff71b8c`, RSA over sha256 of the package) |
| served index | `x86_64-repodata` (2372 B, `sha256 4719f7f5c687ec5c819f70e993ea3f0b0eb13d6fb73e32550b99efdfbd2f78f2`), advertising `discover-6.8.4_21` |
| index identity | `signature-by = Void Linux Stores <noreply@github.com>` |
| index URL | `https://bluesloth.github.io/void-linux-discover/x86_64-repodata` |
| release tag | `stores-r15` = `7b34a1a40e3ea63430d7741652aa4e4fae0b5b76` (publish commit `78f9a63…`, source commit `c574269…`) |
| package plugin | `usr/lib/qt6/plugins/discover/xbps-backend.so` md5 `af835c998de59f2e2aa9ce250495a232`; notifier plugin `usr/lib/qt6/plugins/discover-notifier/XbpsNotifier.so` md5 `6a0b3f0742bfb316097c282f07d7792b` |

`discover-6.8.4_21` is the **`[UPSTREAM-6.8.4]`** rebase: template
`version=6.7.5, revision=20` → `version=6.8.4, revision=21` (outranks
upstream's `6.8.4_1`), adding upstream's build and runtime dependencies
(`kf6-karchive`, `kf6-kuserfeedback`, `kf6-kauth`, `libostree`, `discount`,
`kde-plasma-base` / `KDE_Plasma.6.8.4`). Both carried patches were regenerated
against 6.8.4: `featured-all-backends.patch` now collects featured-URI results
through `AggregatedResultsStream` from every application backend, and
`custom-flatpak-user-scope.patch` keeps arbitrary user remotes in the user
installation. The xbps backend was adapted to upstream's new
`Transaction(AbstractResource *, Role, AddonList, bool)` constructor, which
makes the resource the transaction's `QObject` parent, and
`XbpsResource.h` now includes `<QDate>` explicitly. The optional Flatpak
runtime dependency, native xbps backend, polkit actions and
`discover-xbps-refresh` helper are unchanged in contract.

Earlier releases retain their `.xbps` and `.sig2` files at the repository
root (build numbers are not pruned); the index advertises only the newest
build. `stores-r14` (2026-11-21) served `discover-6.7.5_20`, the
`[FEATURED-ALL-BACKENDS]` release; `stores-r13` (2026-11-21) served
`discover-6.7.5_19`; `stores-r12` (2026-11-20) served `discover-6.7.5_18`;
`stores-r11` (2026-11-20) served `discover-6.7.5_16`
(`[CUSTOM-FLATPAK-USER-SCOPE]`); `stores-r10` (2026-11-20) served
`discover-6.7.5_15`; `stores-r9` (2026-11-20) served `discover-6.7.5_14`;
`stores-r8` (2026-11-06) served `discover-6.7.5_12` (tray notifier);
`stores-r7` (2026-11-06) served `discover-6.7.5_12`; `stores-r6` served
`discover-6.7.5_11`; `stores-r5`/`stores-r4` served `discover-6.7.5_10`;
`stores-r3` served `_9`; `stores-r2` served `_8`; `stores-r1` served `_7`.
See `CHANGELOG.md` for the release records and the index-order analysis.

## Verifying a package signature

`.sig2` is a **raw RSA signature over the package's binary sha256** — it is not
an `openssl dgst -verify` over the hex digest, which is the form older project
notes recorded and which fails. The working check:

```sh
xbps-digest discover-*.x86_64.xbps > digest.hex
openssl dgst -sha256 -binary discover-*.x86_64.xbps > digest.bin
openssl pkeyutl -verify -pubin -inkey void-discover-repo-signing.pub.pem \
    -sigfile discover-*.x86_64.xbps.sig2 -in digest.bin -pkeyopt digest:sha256
# -> Signature Verified Successfully
```

(`xbps-install` performs the equivalent check itself and prints
`verifying RSA signature…` before unpacking.)
