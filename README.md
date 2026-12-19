# OW_mods

Manifest for an offline library of open-weight models and the software used to run, quantize,
abliterate and fine-tune them.

- `library.json` - the manifest read by model-sync. It lists every item (Hugging Face models and
  datasets, GitHub releases and source snapshots, pinned URLs, container images) with its tier and
  target folder.
- `locks/` - pinned Python wheel lists (exact download URL, sha256 and size) referenced by
  `library.json` as `locks/<group>__<env>.json`.
- `MODEL_NOTES.md` and `notes/` - per-model capability, runtime, and hardware notes (also synced
  into each model's `notes/NOTES.md` folder).

Raw manifest URL:
`https://raw.githubusercontent.com/lowtide-relay/OW_mods/main/library.json`

The files here are only lists of download locations and documentation; no model weights or binaries
are stored in this repository. Updates appear as new commits on `main`.
