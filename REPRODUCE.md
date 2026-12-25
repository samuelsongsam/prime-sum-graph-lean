## Starting from the GitHub repository

Download the [complete source archive](https://github.com/samuelsongsam/prime-sum-graph-lean/raw/6f1fd3998f97e2d3cc769d5c7d409e5d0f75e834/prime-sum-graph-lean-source.tar.gz) or use the archive in your clone. Verify and unpack it before running the steps below:

```sh
printf '%s\n' 'd9ee4c10541a7c121318f332f2e0d4fbfbd31f4beb101f50df4fb97779e4e49b  prime-sum-graph-lean-source.tar.gz' | sha256sum -c -
mkdir -p prime-sum-source
tar -xzf prime-sum-graph-lean-source.tar.gz -C prime-sum-source
cd prime-sum-source
python3 replay.py --verify-only
```

The source tree, replay scripts, dependency locks, notices and provenance are inside the archive. All commands below are run in the extracted source directory.

# Reproducing the proof

Requirements: Lean v4.33.1, its standard toolchain, Python 3, Git, a sufficiently provisioned machine (ample disk and RAM for the analytic dependencies), and the pinned dependencies. Lean and mathlib versions must not be silently upgraded. The exact source manifest and dependency locks are in this tree.

1. Verify the source files and dependency DAG:

   ```sh
   python3 replay.py --verify-only
   ```

2. Clone [Formal Conjectures](https://github.com/google-deepmind/formal-conjectures) and check out commit `9097e2f90e66d2f6244209cb1c07f7120d17ec53`. From that checkout, install the repository's fixed Lean toolchain and fetch its Mathlib cache using the supported Lake cache command, e.g. `lake exe cache get`. The exact Mathlib revision is `0df444a360eaa60ab8c11dca51a86af692955474`; `dependency-lock.json` records every package revision. Ensure all referenced dependency libraries are present. The replay script checks the exact revisions and refuses an inherited project LEAN_PATH.

3. To verify the project's full implication from the two explicit published finite propositions, in a fresh copy of this repository run:

   ```sh
   python3 replay.py --deps /absolute/path/to/formal-conjectures --jobs 2
   ```

   The script compiles each module into a newly created prefix and checks the exact target and the standard axiom reports in `CheckOriginalFromFinite`.

4. To verify the original theorem without the two explicit premises, use the exact external GRHPort commit `88a692271d095487f7baff924376d13a45ad551d`. The source and release are at [GRHPort](https://github.com/luizfneves404/grh-port/tree/88a692271d095487f7baff924376d13a45ad551d); the independently verified original proof and attribution are documented [here](https://mrubinst.github.io/grh-lean-verification/) and [here](https://github.com/lsernau/grh-lean/tree/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact).

   You can build that external library from its exact source and fixed packages, or use its [pinned compiled release](https://github.com/luizfneves404/grh-port/releases/tag/oleans-88a692271d09). The expected release SHA-256 is:

   `364da7f0cd00fda14af37ce4aaccce98959ccc08e26347755f1af4000d757397`

   Download the release archive and use the included safe hash-checking extraction script:

   ```sh
   python3 extract_grh_release.py /path/to/grh-port-oleans.tar.zst /path/to/new-grh-objects
   python3 replay.py --deps /absolute/path/to/formal-conjectures --grh-objects /absolute/path/to/new-grh-objects --jobs 2
   ```

   The script checks each of the 803 fixed compiled objects against the exact manifest and then compiles the full project and the final ordinary Lean entry point. Alternatively provide a clean pinned source-built GRHPort checkout with `--grh /absolute/path/to/grh-port`. A separate source build of an already-verified third-party library is optional here; its status should be recorded distinctly from the verification of this project.

For each fresh full replay, use a clean copy of the source tree (the replay script deliberately refuses to reuse `fresh-objects` or `fresh-logs`). A successful closed theorem audit reports exclusively the Lean standard axioms `propext`, `Classical.choice`, and `Quot.sound`. Neither external archive integrity nor a successful conditional proof in step 3 alone is a closed proof of the original statement.

