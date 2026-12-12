# mmat

[English](README.en.md) | [中文说明](README.zh-CN.md)

My minimal alignment toolkit: a Rust library and command for whole-genome alignment compatible with FastGA 1.5.1, and BLAST-like placement of sequences in a genome.

This fork adds FastGA 1.5.1 compatibility, optional FastGA 1.2 behavior, soft masking, PAF `cs:Z:` output, and deterministic parallel processing across the alignment pipeline.

## AI assistance disclosure

This change set was developed with AI assistance using the following tools and models:

- **Gemini 4 Carbon, highest thinking level**.
- **Kimi K3.1 Pro, max thinking level**.

## Install

### Static Linux x86-64 executable

Download `mmat-v0.3.0-x86_64-unknown-linux-gnu.tar.gz` from this fork's [releases page](https://github.com/xiekunwhy/mmat/releases), then run:

```sh
tar -xzf mmat-v0.3.0-x86_64-unknown-linux-gnu.tar.gz
./mmat --version
./mmat align --help
```

The executable is statically linked and does not require Rust, Cargo, or a C/C++ runtime on the target Linux x86-64 machine. `SHA256SUMS.txt` contains checksums for the executable and archive.

### Build from source

Rust 1.91 or newer is required:

```sh
cargo install --path .
# or, for the upstream crate:
cargo install mmat
```

The fastest code paths use AVX2 on x86-64 CPUs; other supported CPUs use scalar code with the same output.

## Commands

- `mmat search QUERIES GENOME`: BLAST-like sequence search with e-values, tabular output, SAM, or CRAM.
- `mmat place QUERIES GENOME`: report each query's best placement and alternatives as a table, SAM, or CRAM.
- `mmat align GENOME_A [GENOME_B]`: align two genomes, or one genome with itself, using FastGA 1.5.1 behavior by default and no persistent index files.
- `mmat compat FastGA ARGS...`: run a FastGA-compatible command line through `mmat align`.
- `mmat index GENOME`: save a reusable genome index for `search` and `place`.

The library exposes the same alignment, search, placement, PAF, SAM, and CRAM functionality as Rust values.

## FastGA compatibility

### FastGA 1.5.1 and 1.2 modes

The default is `FastgaVersion::V1_5`. Use either of the following to reproduce FastGA 1.2 behavior:

```sh
mmat align --fastga 1.2 A.fa B.fa
mmat compat FastGA --fastga=1.2 A.fa B.fa
```

FastGA 1.5.1 support includes:

- `TMap`-based `(12,8)` closed-syncmer selection.
- Retention of all sampled 40-mers, with frequency filtering deferred to adaptive seed merging.
- Updated pairwise and self adaptive merging, including FastGA's thread-dependent self seed counts.
- FastGA 1.5 `Sampled:` and seed-density counts, truncated `dv:f:` values, PAF, PSL, CIGAR, and trace reconstruction.
- The FastGA 1.2 hash, index-time frequency filtering, ring-buffer behavior, and rounded `dv:f:` format in compatibility mode.

### Soft masking

- `-M` / `--soft-mask`: mask adaptive seeds in lower-case FASTA intervals.
- `--mask-query FILE` / `--mask-target FILE`: apply one or more `.bed`, `.bed.gz`, or `.bed.bgz` files to the query or target genome.
- Overlapping and adjacent intervals are unioned, mapped onto contigs, and converted to mask-prefix lengths (`pbg`).
- Only seeds completely covered by a mask are removed; frequency counting occurs before mask filtering.
- `mmat compat FastGA` supports `#`, `#mask.bed`, `-M`, and `-L:<log>`.

`.1ano` files are not read directly; use standard BED files instead. Results have been checked against official FastGA with a prebuilt masked GIX.

### PAF, PSL, CIGAR, and `cs:Z:`

Use `-F` with FastGA-style output modifiers:

```sh
mmat align -F paf A.fa B.fa
mmat align -F pafx A.fa B.fa
mmat align -F pafm A.fa B.fa
mmat align -F pafs A.fa B.fa
mmat align -F pafS A.fa B.fa
mmat align -F pafxs A.fa B.fa
mmat align -F psl A.fa B.fa
```

`cg:Z:` carries the CIGAR and `cs:Z:` carries short or long base-difference strings. Reverse-strand sequences, coordinates, PSL blocks, and `-v` counts are supported. `--counts` prints FastGA-style counts and `--counts=tsv` prints a table.

The following remain explicitly unsupported: symmetric seeds `-S`, `.1aln`, `.1gdb`, `.gix`, `.1ano`, and non-default `-l` / `-i`.

## Parallel implementation

The update covers the full alignment pipeline:

- Parallel unstable sorting and stable sorting based on `(key, original_index)`.
- Dynamically assigned index scans, parallel entry decoding, and 12-mer prefix-panel seed merging for large partitions.
- Parallel bucket loading, sorting, and contig-pair organization.
- `SplitPair` wave processing along independent triple boundaries for very large contig pairs.
- Ordered replay for diagonal crossings, unknown buffer tails, and other dependencies on prior FastGA state.
- Per-contig path caches, reusable sequence/work buffers, ordered PAF chunks, and more temporary I/O files.
- Deterministic PAF, PSL, CIGAR, and `cs:Z:` output across thread counts.

## Main implementation files

| File | Purpose |
|---|---|
| `src/par.rs` | Parallel sorting, stable ordering, and scheduling |
| `src/align/index.rs` | TMap, index layout, scanning, and entry construction |
| `src/align/seeds.rs` | FastGA 1.5/1.2 adaptive merging and counts |
| `src/align/mask.rs` | Implicit/BED masks, interval unions, and `pbg` |
| `src/align/mod.rs` | End-to-end scheduling, memory budgets, and replay |
| `src/align/hits.rs` | Large-pair splitting, wave tasks, and finalization |
| `src/align/wave.rs` | Thread-local out-of-bounds state and shared flags |
| `src/align/realign.rs` | Per-contig caches and path-workspace reuse |
| `src/align/store.rs` | Reusable reads, temporary files, and larger blocks |
| `src/align/paf.rs` | FastGA `dv`, CIGAR, CS, and PSL output |
| `src/alignment.rs`, `src/paf.rs` | Short/long CS APIs and writer support |
| `src/bin/mmat/*.rs` | CLI options, compatibility arguments, and help text |
| `tests/align.rs` and internal test modules | Version, mask, hash, and parallel regressions |

## Verification

Validation performed under WSL Linux with Rust 1.91:

- `cargo test --all-features --locked`: **142 passed, 4 ignored**.
- Release build and targeted FastGA and parallel-sort tests passed.
- Official FastGA 1.5.1 comparisons: eight pairwise output forms with 97 records each and five self-comparison forms with 501 records each, byte-identical after sorting.
- Official prebuilt masked-GIX comparisons matched 71 masked records; implicit-plus-BED masking matched 51 records and their counts.
- PAF, PAFX+CS, and PSL outputs matched at 1, 2, 4, 8, 16, 32, 64, and 128 threads.
- A constructed pair with 428,976 seeds and 25 hits produced one identical result across 20 repeated runs at both 16 and 32 threads.
- `--memory 1M` spilling, default LSF thread selection, and invalid temporary-directory handling passed.

## Compatibility boundaries

- FastGA's fresh-FASTA masking behavior can differ from its masked-index path because of upstream command construction. This implementation applies implicit and BED masks directly and matches official FastGA with a prebuilt masked GIX.
- Self-comparison seed counts may vary by thread count according to FastGA's rules; PAF/PSL content remains deterministic.
- Historical performance figures are not new FastGA 1.5.1 benchmarks. Run large-genome regressions and measure stage timings, peak memory, and parallel speedup before making new performance claims.

## Licence

MIT (`LICENSE`), except the parts of `mmat align` ported from FastGA, which retain FastGA's BSD-style licence (`LICENSE-FastGA`).
