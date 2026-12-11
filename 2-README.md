# Test copy of the Quran app (v53b)

Live: https://moamen-quran.github.io/quran-app-test/

## Backup and mirror record

Frozen snapshots go to GitHub Releases (site.zip + MANIFEST + SHA256, dated by version).
The mirror is a copy on a second host, updated only after the build has been tested on the emulator and reviewed.

| Date | Version | Snapshot (frozen) | Mirror host | Verification |
|---|---|---|---|---|
| 2026-12-12 | v62i | قيد الانتظار / pending | none yet (deferred) | deployed and hash-checked 214/214; open defects: colour chip label/theme drift, back control on inner screens, "page 0" in the failure box, A+/A-/tajweed buttons, five "soon" rows |

Do not write "frozen" in this table until the Release actually exists.

## Deploy route

Base64 parts in `backup/<version>/` (600,000 bytes each) plus the `DEPLOY` file naming the folder.
A push to `main` that touches `DEPLOY` or `backup/**` rebuilds `site.zip` and publishes it.

## Protected sites, do not touch

- https://moamen-quran.github.io/quran-app/
- https://moamen-quran.pages.dev/
- https://moamen-quran.tiiny.site/
