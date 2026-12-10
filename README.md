# OW_mods

Manifest for an offline library of open-weight models and the software used to run, quantize,
abliterate and fine-tune them.

- `library.json` - the manifest read by model-sync. It lists every item (Hugging Face models and
  datasets, GitHub releases and source snapshots, pinned URLs, container images) with its tier and
  target folder.
- `locks/` - pinned Python wheel lists (exact download URL, sha256 and size) referenced by
  `library.json` as `locks/<group>__<env>.json`.

Raw manifest URL:
`https://raw.githubusercontent.com/lowtide-relay/OW_mods/main/library.json`

The files here are only lists of download locations; no model weights or binaries are stored in this
repository. Updates appear as new commits on `main`.
