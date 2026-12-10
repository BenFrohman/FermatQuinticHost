# Official CI kernel certificate: run 47090228873 on commit 79fe0535

`kernel-certificate-run47090228873.zip` is the GitHub Actions artifact `kernel-certificate`
(artifact id 15710777350) from the push run of the workflow "Kernel certificate":

- Run: https://github.com/BenFrohman/FermatQuinticHost/actions/runs/47090228873 (conclusion: success)
- Commit: 79fe0535066551217c033c5ff5dc06f6bbb3a16c (main, "Merge pull request #6 from BenFrohman/ga50-ci-layout")
- Run date: 2026-12-03 04:51 CT (10:51 UTC)
- Artifact expires on GitHub: 2027-03-03
- Zip SHA-256: abd264f4237f50a4dbd35cfe836841c808253dd30c9400c239062589dc9692bb

The zip is committed byte-for-byte as GitHub produced it (downloaded from the artifact API; its
members were checked against `gh run download` of the same artifact). The Lean sources, lakefile,
lake-manifest.json and lean-toolchain at 79fe0535 are identical to those on `main` when this file was added.

Contents (8 files, unmodified; SHA-256 of each in `SHA256SUMS.txt`):
KernelCertificateAudit.lean, axioms.raw.txt, axioms.txt, build.log, environment.txt, leanchecker.txt, modules.txt, sorry-scan.txt.

Result lines, quoted from the files:
- environment.txt: `lean-toolchain: leanprover/lean4:v4.22.0`
- build.log: `Build completed successfully.`
- sorry-scan.txt: `RESULT: 0 hits`
- axioms.txt: `AUDIT PASS: 19 theorems in 1 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- leanchecker.txt: `RESULT: 1 of 1 modules replayed through the kernel, 0 failures`

Why a zip and not the extracted files: the artifact's generated `KernelCertificateAudit.lean`
has no module header and is not a built module, so committing it extracted would put an
unbuilt `.lean` file in the tree. The zip keeps every artifact file exactly as CI produced it.

The older certificate files elsewhere in certificates/ (run 41794839040, run 43954444749) are unchanged and kept as history.
