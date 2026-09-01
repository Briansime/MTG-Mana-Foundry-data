# ManaFoundry SharedData (release packs)

Public **GitHub Release assets** for ManaFoundry optional seed packs (`data-manifest.json` + flat `*_seed.sqlite.gz`).  
This is **not** the app source repo. App installers, App Update (`latest.json` / NSIS), and AGPL Corresponding Source stay on the [`MTG-Mana-Foundry`](https://github.com/Briansime/MTG-Mana-Foundry) app channel.

ManaFoundry downloads these packs into Staging via **Updates → Optional Release Packs → Check / Download**, then merges with gap-fill rules (does not overwrite newer local rows; does not touch vaults).

## License (this data repo)

**No open-data license is attached** to Release pack bytes. Packs are provided for use with ManaFoundry only. Do not treat this repository as a general redistributable dataset.

**AGPL-3.0** applies to the **ManaFoundry desktop app** when distributed with `scanner-ml` / Milo — see that repo’s `LICENSE` and `THIRD_PARTY_NOTICES.md`. AGPL does **not** relicense these seed packs. Milo weights and recognition catalogs are **not** SharedData assets in this repo.

---

## Attribution and redistribution gates

| Source | What it relates to | Credit | Public SharedData status |
|--------|--------------------|--------|--------------------------|
| [TopDeck.gg](https://topdeck.gg) | Tournament meta seed (`tournament_meta_seed.sqlite.gz`) | Tournament / meta deck data from TopDeck.gg | **Pending** — public upload omitted (`-SkipTournament`) until redistribution approved |
| [Commander Spellbook](https://commanderspellbook.com) | Combos | Combo lines from Commander Spellbook | **Not shipped as a pack** — never upload `combo_seed.sqlite.gz` to public Releases (`-SkipCombos` permanent for public/EOD). Users bootstrap/refresh Spellbook from Spellbook’s official CDN bulk (`variants.json.gz`) in ManaFoundry Updates |
| [MTG Nexus](https://www.mtgnexus.com) | Combos (when used with Spellbook) | Combo lines from MTG Nexus | **Not shipped** — no official Nexus bulk dump; live Updates only; keep `-SkipCombos` |
| [Milo / CollectorVision](https://github.com/HanClinto/CollectorVision) | Scanner recognition (ONNX + Scryfall embedding catalog) | Clint Herron / HanClinto Games LLC; **AGPL-3.0** | **Not a SharedData pack** — optional download via app installer or in-app **Install recognition catalog**; source/license obligations live on the **app** repo |

Status values: **Pending** = third-party gate still open for a public seed pack; **Not shipped** = product policy (CDN or app channel instead of this repo).

Other packs commonly shipped here (when present): price history, embeddings. Card scores usually ship inside the app binary, not this repo.

---

## Operator notes

1. Export from a rich Dev Master into sandbox Staging (gitignored) in the ManaFoundry workspace.
2. Upload with `upload-release-bundles.ps1` (defaults to this repo). Public/EOD: keep `-SkipTournament` while TopDeck is Pending, and **always** `-SkipCombos` (never `-IncludeCombos` on public Releases).
3. Create a GitHub Release on this repo (tag may match app SemVer) and attach `data-manifest.json` plus changed pack assets only.

Questions about redistribution: contact the ManaFoundry operator — do not assume third-party APIs grant bulk republish rights.
