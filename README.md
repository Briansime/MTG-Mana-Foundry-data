# ManaFoundry SharedData (release packs)

Public **GitHub Release assets** for ManaFoundry optional seed packs (`data-manifest.json` + flat `*_seed.sqlite.gz`).  
This is **not** the app source repo. App installers and App Update stay on the private `MTG-Mana-Foundry` Releases channel.

ManaFoundry downloads these packs into Staging via **Updates → Optional Release Packs → Check / Download**, then merges with gap-fill rules (does not overwrite newer local rows; does not touch vaults).

**No open-data license is attached.** Packs are provided for use with ManaFoundry. Do not treat this repository as a general redistributable dataset.

---

## Attribution and redistribution approval

| Source | What it relates to | Credit | Redistribution for public seed packs |
|--------|--------------------|--------|--------------------------------------|
| [TopDeck.gg](https://topdeck.gg) | Tournament meta seed (`tournament_meta_seed.sqlite.gz`) | Tournament / meta deck data from TopDeck.gg | **Pending** — public upload omitted (`-SkipTournament`) until approved |
| [Commander Spellbook](https://commanderspellbook.com) | Combos seed (`combo_seed.sqlite.gz`) | Combo lines from Commander Spellbook | **Pending** — public upload omitted (`-SkipCombos`) until approved |
| [MTG Nexus](https://www.mtgnexus.com) (when included) | Combos seed (with Spellbook) | Combo lines from MTG Nexus | **Pending** — same gate as combos pack |
| [Milo](https://github.com) (card recognition / Scryfall catalog ML) | In-app Scanner recognition catalog — **not** a Release pack in this repo | Recognition catalog / weights used by ManaFoundry’s scanner ML path | Follow Milo / AGPL terms in the **app** build (personal / non-distributed builds as documented). Not uploaded as SharedData here. |

Status values: **Pending** = not uploaded to public Releases; **Approved** = operator may include that pack on public Releases after written permission.

Other packs commonly shipped here (when present): price history, embeddings. Card scores usually ship inside the app binary, not this repo.

---

## Operator notes

1. Export from a rich Dev Master into gitignored `release_bundles/` in the ManaFoundry workspace.
2. Upload with `upload-release-bundles.ps1` (defaults to this repo). Prefer `-SkipTournament` / `-SkipCombos` while rows above are **Pending**.
3. Create a GitHub Release on this repo (tag may match app SemVer) and attach `data-manifest.json` plus changed pack assets only.

Questions about redistribution: contact the ManaFoundry operator — do not assume third-party APIs grant bulk republish rights.
