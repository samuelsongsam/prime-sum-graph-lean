# Hamiltonian paths in the prime-sum graph — Lean formalization

Companion code for the formalization of Brendan D. McKay's [MathOverflow question 450427](https://mathoverflow.net/questions/450427/hamiltonian-paths-in-the-prime-sum-graph) (2023), and the corresponding [Left to Solve statement](https://lefttosolve.com/p/mo-450427).

The research contribution concerns the graph theorem, not the Riemann hypothesis or Dirichlet GRH. It was developed by Xintong Song (School of Finance, Renmin University of China) with substantial AI assistance. The existing independent formalization by Levent Alpöge with Claude and its GRHPort adaptation supply the external analytic theorem; full credit is retained in the LICENSES directory inside the complete source archive and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## The exact theorem

For every natural number n ≥ 2 and distinct endpoints a,b in {1,…,n}, the graph with edges between distinct labels whose sum is prime admits an a-to-b Hamiltonian path if and only if:

- n odd: both endpoints odd;
- n even: the endpoints have opposite parity;
- the pair (n,{a,b}) is neither (5,{1,3}) nor (6,{1,2}).

The exact Lean target `OMA.S_mo_450427.mainType` is defined from the original statement without using an admitted theorem. The entry point is `src/CheckOriginalFromGRHPort.lean`, and the main mathematical argument is `PrimeSumColdCP247FourStageActual.original_from_two_published` in `src/CP247FourStageActual.lean`. Its two finite analytic input propositions are made explicit in `src/CheckOriginalFromFinite.lean`. The alternative linkage discharges them using the pinned external primitive Dirichlet GRH theorem. The external statement is not a new proof of GRH by the present project.

## Download the complete source

**[Download the complete Lean source archive (10 MB)](https://github.com/samuelsongsam/prime-sum-graph-lean/raw/6f1fd3998f97e2d3cc769d5c7d409e5d0f75e834/prime-sum-graph-lean-source.tar.gz)**. The immutable source-package commit is [6f1fd3998f97e2d3cc769d5c7d409e5d0f75e834](https://github.com/samuelsongsam/prime-sum-graph-lean/tree/6f1fd3998f97e2d3cc769d5c7d409e5d0f75e834). SHA-256: `d9ee4c10541a7c121318f332f2e0d4fbfbd31f4beb101f50df4fb97779e4e49b`.

Extract it with `tar -xzf prime-sum-graph-lean-source.tar.gz` into an empty directory. All Lean files, source provenance, license notices, version locks, and the replay scripts are inside the archive. Paths beginning with `src/` refer to its extracted contents.

## Source and reproducibility

The source manifest contains 6,160 project modules (including explicitly attributed imported/derived analytic modules and certificates), plus 80 verified helper modules. No compiled proof objects, unpublished project logs or private user data are part of this source tree. See [REPRODUCE.md](REPRODUCE.md) for the exact toolchain, dependency pins, clean project build and final theorem check. See `SOURCE-PROVENANCE.tsv` inside the archive for exact per-file byte-identities and path-level modification records; absence of a matching upstream filename does not imply sole original authorship.

The formalization is distinct from official platform acceptance or journal peer review. The repository is a reproducibility artifact, not an announcement of either acceptance.

## Verification status

The earlier exact closed Lean kernel proof passed a transitive axiom audit of 319,221 reachable declarations with only `propext`, `Classical.choice`, and `Quot.sound`. The complete project source reconstruction (6,160 modules and 80 helpers) has been checked. A subsequent ordinary combined replay using the pinned external release successfully imported the dependencies but reached its time limit before the new declaration check returned; this is not a new pass or a proof rejection. The external GRH theorem is a separately verified dependency, not a contribution of this project. The published archive has been independently downloaded and matched to its expected SHA-256.
