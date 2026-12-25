# Hamiltonian paths in the prime-sum graph — Lean formalization

Companion code for the formalization of Brendan D. McKay's [MathOverflow question 450427](https://mathoverflow.net/questions/450427/hamiltonian-paths-in-the-prime-sum-graph) (2023), and the corresponding [Left to Solve statement](https://lefttosolve.com/p/mo-450427).

The research contribution concerns the graph theorem, not the Riemann hypothesis or Dirichlet GRH. It was developed by Xintong Song (School of Finance, Renmin University of China) with substantial AI assistance. The existing independent formalization by Levent Alpöge with Claude and its GRHPort adaptation supply the external analytic theorem; full credit is retained in [LICENSES](LICENSES/) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## The exact theorem

For every natural number n ≥ 2 and distinct endpoints a,b in {1,…,n}, the graph with edges between distinct labels whose sum is prime admits an a-to-b Hamiltonian path if and only if:

- n odd: both endpoints odd;
- n even: the endpoints have opposite parity;
- the pair (n,{a,b}) is neither (5,{1,3}) nor (6,{1,2}).

The exact Lean target `OMA.S_mo_450427.mainType` is defined from the original statement without using an admitted theorem. The entry point is `src/CheckOriginalFromGRHPort.lean`, and the main mathematical argument is `PrimeSumColdCP247FourStageActual.original_from_two_published` in `src/CP247FourStageActual.lean`. Its two finite analytic input propositions are made explicit in `src/CheckOriginalFromFinite.lean`. The alternative linkage discharges them using the pinned external primitive Dirichlet GRH theorem. The external statement is not a new proof of GRH by the present project.

## Source and reproducibility

The source manifest contains 6,160 project modules (including explicitly attributed imported/derived analytic modules and certificates), plus 80 verified helper modules. No compiled proof objects, unpublished project logs or private user data are part of this source tree. See [REPRODUCE.md](REPRODUCE.md) for the exact toolchain, dependency pins, clean project build and final theorem check. See [SOURCE-PROVENANCE.tsv](SOURCE-PROVENANCE.tsv) for exact per-file byte-identities and path-level modification records; absence of a matching upstream filename does not imply sole original authorship.

The formalization is distinct from official platform acceptance or journal peer review. The repository is a reproducibility artifact, not an announcement of either acceptance.

