# ManaFoundry Public Distribution

This repository is the **public distribution channel** for ManaFoundry, a local-first
Magic: The Gathering collection vault for Windows.

It carries the distributable artifacts only:

- the approved Windows application package and its detached signature,
- the signed `latest.json` the in-app updater reads,
- the signed `data-manifest.json` that lists the shared-data packs,
- the fully enriched **Master Catalog Snapshot**, published as immutable multipart pieces,
- the remaining shared-data packs.

It carries **no** source code, no changelog, no development artifacts, and no credentials.
The development history and the release notes live in the private repository.

> The repository name is a historical artifact and stays stable so every published URL
> keeps working. Only the description and this README changed.

## 1. What this repository contains

| Artifact | Stable URL | Purpose |
|---|---|---|
| `latest.json` | [https://github.com/Briansime/MTG-Mana-Foundry-data/releases/latest/download/latest.json](https://github.com/Briansime/MTG-Mana-Foundry-data/releases/latest/download/latest.json) | The signed app-update manifest. The in-app updater reads it to find the newest approved build. |
| `data-manifest.json` | [https://github.com/Briansime/MTG-Mana-Foundry-data/releases/latest/download/data-manifest.json](https://github.com/Briansime/MTG-Mana-Foundry-data/releases/latest/download/data-manifest.json) | The signed manifest that lists the shared-data packs and the Master Catalog offer. |
| `data-manifest.json.minisig` | [https://github.com/Briansime/MTG-Mana-Foundry-data/releases/latest/download/data-manifest.json.minisig](https://github.com/Briansime/MTG-Mana-Foundry-data/releases/latest/download/data-manifest.json.minisig) | The detached signature for `data-manifest.json`. |
| Master Catalog Snapshot | See [section 3](#3-the-master-catalog-snapshot) | The fully enriched card catalog. |
| Shared-data packs | See [section 4](#4-the-remaining-shared-data-packs) | The optional and required data packs. |

## 2. Latest approved application package

The newest approved Windows build is always reachable through the stable
`releases/latest` URL. The updater resolves it through `latest.json`:

```
https://github.com/Briansime/MTG-Mana-Foundry-data/releases/latest/download/latest.json
```

`latest.json` carries the version, the download URL, and the detached
signature of the installer. The URL always points at an **immutable tag**, so the
updater can never fetch a different build than the signature describes.

## 3. The Master Catalog Snapshot

The Master Catalog Snapshot is the fully enriched card catalog: every card, every
printing, every face, and the enrichment tables the app needs.

It is published as **multipart pieces** because the archive is larger than GitHub's
2 GiB per-asset limit.

### Multipart semantics

- The pieces are **byte chunks of one gzip stream**, not separate archives. They are
  concatenated in index order and then decompressed.
- The file names are `<base>.partNNN-of-MMM.gz`, with **1-based** file numbers and a
  **0-based** `index` in the manifest.
- The per-piece SHA-256 hashes live in the `parts[]` array of `data-manifest.json`.
- The **archive-level** SHA-256 and size live in the snapshot metadata
  (`<base>.meta.json`) and are the authoritative integrity gate. The per-piece list is
  optional: a client that only has the metadata can still verify the whole archive.

### Verifying a snapshot

1. Download every piece named in `data-manifest.json`.
2. Concatenate the pieces in `index` order.
3. Verify the concatenated archive against `archiveSha256` and `archiveSizeBytes` from
   the snapshot metadata.
4. Decompress and open the SQLite file.

## 4. The remaining shared-data packs

| `price_history` | `price_history_seed.sqlite.gz` | Required | Historic price archive. It is large because it covers every recorded price point, and it is what makes the price-history charts work offline. |
| `embeddings` | `card_embeddings_seed.sqlite.gz` | Required | Pre-computed card text embeddings. They let the Deck Builder and the deck analyzer score cards without a network call or an API key. |
| `tournament_meta` | `tournament_meta_seed.sqlite.gz` | Optional | Tournament metagame data: which decks were played, and how they overlapped. It powers the metagame views. |
| `card_scores` | `card_scores_seed.json` | Required | Per-card community scores (salt and EDHREC synergy). It is small and is applied on top of the Master Catalog. |

Direct links:

- [`price_history_seed.sqlite.gz`](https://github.com/Briansime/MTG-Mana-Foundry-data/releases/latest/download/price_history_seed.sqlite.gz)
- [`card_embeddings_seed.sqlite.gz`](https://github.com/Briansime/MTG-Mana-Foundry-data/releases/latest/download/card_embeddings_seed.sqlite.gz)
- [`tournament_meta_seed.sqlite.gz`](https://github.com/Briansime/MTG-Mana-Foundry-data/releases/latest/download/tournament_meta_seed.sqlite.gz)
- [`card_scores_seed.json`](https://github.com/Briansime/MTG-Mana-Foundry-data/releases/latest/download/card_scores_seed.json)

The **Required** packs are applied by Update All. The **Optional** packs are large or
specialised, so they stay under Updates → Optional Release Packs.

## 5. Stable and immutable download URLs

| Kind | URL form | Behaviour |
|---|---|---|
| Stable (latest) | `https://github.com/Briansime/MTG-Mana-Foundry-data/releases/latest/download/<asset>` | Always resolves to the newest published asset. Use this for "give me the current build". |
| Immutable (historical) | `https://github.com/Briansime/MTG-Mana-Foundry-data/releases/download/<tag>/<asset>` | Always resolves to that exact asset. Use this for rollback and for reproducible installs. |

Never hard-code a tag in a client. Use the stable URL for discovery and the immutable
URL only when a specific version is required.

## 6. Versioning model and precedence

- The **application** is versioned by its Git tag (`vX.Y.Z`). The tag is the version.
- The **Master Catalog Snapshot** has its own `snapshotId`, its own `generated` stamp,
  and its own `schemaVersion`. It is versioned independently of the app.
- The **shared-data packs** each carry their own `generated` stamp and content hash.

Precedence when several sources offer the same data:

1. The **newest** `generated` stamp wins.
2. A **newer local** copy is never replaced by an **older** public artifact. The client
   refuses the downgrade and says so.
3. An **unknown** stamp on either side never blocks an update — the client falls back to
   the ordinary download path rather than guessing.

## 7. Signature and checksum verification

- `data-manifest.json` is signed with a detached Minisign signature in
  `data-manifest.json.minisig`. The client verifies the signature **before** it
  trusts the manifest.
- Every pack carries a `content_sha256`. Every Master Catalog piece carries a
  `content_sha256`, and the archive carries `archiveSha256`.
- The app package carries a detached `.sig` next to the installer, and the
  `latest.json` signature must match the shipped installer's signature.

A client that cannot verify an artifact must refuse it. It must never install an
unverified build.

## 8. Attribution, licensing, and non-endorsement boundaries

ManaFoundry is an independent project. It is **not** affiliated with, endorsed by, or
sponsored by Wizards of the Coast or any other publisher.

Magic: The Gathering, card names, and card images are trademarks of Wizards of the
Coast. This repository distributes **data** derived from public card data sources; it
does not grant any trademark rights.

The application package and the data in this repository are distributed under the terms
in the project's license and third-party notices. The card data itself remains subject
to its upstream providers' terms. See the application's Help → About → Third Party
Notices for the full list.

## 9. Historical releases and rollback

Every published release is immutable and stays downloadable. To roll back:

1. Find the tag you want in the Releases list.
2. Download the installer from
   `https://github.com/Briansime/MTG-Mana-Foundry-data/releases/download/<tag>/<installer>`.
3. Install it over the current version. The installer preserves your vaults, settings,
   and credentials.

The Master Catalog Snapshot can be rolled back the same way: install an older snapshot
from its immutable tag, or use the app's own restore path.

## 10. Takedown and remediation

If an artifact here must be withdrawn — a rights complaint, a bad build, a corrupted
upload — the operator:

1. **Withdraws the offer.** The manifest records a withdrawal with a reason and the
   disabled sources. Clients that see the withdrawal stop offering that snapshot.
2. **Republishes a corrected artifact** under a new snapshot id. A snapshot id is never
   reused for different bytes.
3. **Keeps the historical release** unless the artifact itself is unlawful. A withdrawn
   snapshot is withdrawn from the *offer*, not silently deleted from history.

To report a problem with an artifact, open an issue on the private project repository
or contact the maintainer through the address listed in the application.

## 11. Operator publication order and verification

The publication order matters. The public release is published **last**, so
`releases/latest` only moves once every asset is in place.

```
1. Export the Master Catalog snapshot and prepare its immutable parts.
2. Merge the snapshot offer into data-manifest.json.
3. Sign data-manifest.json → data-manifest.json.minisig.
4. Upload the shared-data packs, the snapshot parts, the snapshot metadata,
   data-manifest.json, and data-manifest.json.minisig.
5. Stage the Windows dist folder and write latest.json.
6. Publish the app release to the public repository (last).
7. Verify: the manifest signature, every content hash, and the remote asset URLs.
```

Verification commands:

```
node scripts/release/master-catalog-publish.mjs --help
node scripts/release/publish-public-app-release.mjs --tag vX.Y.Z --dist <folder>
node scripts/release/verify-windows-release.mjs --tag vX.Y.Z
npm run test:eod
npm run eod:publish-tail:test
```

The publish scripts **dry-run by default**. They print the exact commands and the
problems they found, and they only execute when `--apply` is passed.

---

*ManaFoundry Public Distribution. The repository name is stable; the description and
this README describe what is actually published here.*
