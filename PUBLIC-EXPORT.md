# Public export scope

This repository is the public selection of CMBA Core 0.1.0a7. Six files in it
differ from the original working tree, and this file, PUBLIC-SHA256SUMS and a
workflow job that checks them were added for publication.

`FILE-MANIFEST.json`, `SOURCE-REGISTER.json` and `model/CONTRACT.json` are
unchanged. They record the digests of the original files, so for the six files
below they describe the original bytes, not the bytes published here. The model
identity is the one qualified for 0.1.0a7.

`PUBLIC-SHA256SUMS` lists every file of this public tree except itself. Check it
from the repository root with

    sha256sum -c --quiet PUBLIC-SHA256SUMS

A clone must keep line endings as stored (`git config core.autocrlf false`).

## Files that differ from the original

- docs/release/COMPONENT-INVENTORY.json
- interop/applications-j1.json
- interop/workbench-k1.json
- sources/Cryptographic Admissibility and Jurisdiction.md
- sources/DKN-core-CMBA-session-transcript-2026-11-07.md
- sources/Pasted text(20261108-015154).txt

Five of them, all but the transcript, were adjusted before the first public
commit. In the two conversation sources (the transcript and the pasted text) a local user-profile
name inside quoted file paths is replaced with `user`. The two library sources
that are not listed above are byte-identical to the originals.

## Files added or changed for publication

- PUBLIC-EXPORT.md and PUBLIC-SHA256SUMS (added)
- .github/workflows/ci.yml (a job that checks PUBLIC-SHA256SUMS)

## Known limit

`tests/test_model_and_packaging.py::test_source_register_exact_bytes` compares
the sources with `SOURCE-REGISTER.json` and therefore fails on this public tree
for the three sources listed above. The model pins that test file's digest, so
it is left as qualified. It is not part of the contributor `core` lane.

For the same reason the J and K model checks that pin `interop/applications-j1.json`
and `interop/workbench-k1.json` report a file mismatch on this tree. Those checks
are outside the `core` lane too.
