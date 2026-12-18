# Grading the BLAS

A floating-point accuracy benchmarking harness for DGEMM implementations. The harness sweeps over matrix dimensions and input scaling factors, computes error metrics against a high-precision reference, and produces figures summarizing the results.

## Which branch do I want?

| If you want to... | Use branch |
|---|---|
| **Grade your own BLAS / DGEMM implementation** with the standard tests | [**`main`**](../../tree/main) |
| **Reproduce the results, figures, and tables from the paper** | **`paper_artifact`** (you are here) |

This branch is a frozen snapshot for reproducing the paper. It contains everything on `main`, plus:

- the `paper_artifact/` directory: library install scripts pinned to the versions used, configs for every subtest variant, and one-shot demo scripts;
- a `TEST_CONFIG_MK` hook in the `Makefile` for selecting subtest variants;
- two extra analysis scripts, `scripts/generate_summary_table.py` and `scripts/plot_results_test_2_3_across_impls.py`.

**To reproduce the paper, jump to [Reproducing the Paper's Results](#reproducing-the-papers-results).** If you just want to grade your own implementation, use `main`, which is simpler and gets fixes first.

## Table of Contents

- [Which branch do I want?](#which-branch-do-i-want)
- [Reproducing the Paper's Results](#reproducing-the-papers-results)
- [Requirements](#requirements)
- [One-time setup](#one-time-setup)
- [Specifying a Test Configuration](#specifying-a-test-configuration)
  - [DGEMM config](#dgemm-config-config_filesdgemm_configsmk)
  - [Sweep config](#sweep-config-config_filescommonmk)
- [Running the Tests](#running-the-tests)
- [Description of Tests](#description-of-tests)
- [Output structure](#output-structure)

---

## Requirements

1. A shared or static library exposing `dgemm_` via the standard BLAS Fortran API
2. A C++17 compiler
3. Python 3 (for data visualization)
4. *(optional)* CUDA toolkit with cuBLAS, for the cuBLAS and Ozaki configs

## One-time setup

Install the Python plotting dependencies into the local virtual environment:

```bash
./scripts/install_plot_dependencies.sh
```

---

## Specifying a Test Configuration

### DGEMM config (`config_files/dgemm_configs/*.mk`)

Describes the implementation under test.

| Variable | Purpose |
|---|---|
| `DGEMM_IMPL_NAME` | Label used in output paths |
| `LIB_PATH` | Path to the library exposing the `dgemm_` symbol under test |
| `CXX` | Compiler (`g++`, or `nvcc` when `USE_CUDA=1`) |
| `CXXFLAGS` / `LDFLAGS` | Compiler flags / linker flags |
| `USE_CUDA` | Set to `1` to wrap `cublasDgemm` instead of `dgemm_` |
| `RUN_PREFIX` | optional; string to be prepended to CL invocation of test binary, i.e., `${RUN_PREFIX} ./test1` |
| `OUTER_SCALING` | optional; `1` = compute `D1_inv * ((D1 * A) * (B * D2)) * D2_inv`, where `D1` / `D2` give the rows of `A` / columns of `B` unit norm |
| `INNER_SCALING` | optional; `1` = compute `(A * D) * (D_inv * B)`, where `D` roughly equalizes the norms of the columns of `A` and the rows of `B` |

See `config_files/dgemm_configs/` for ready-made examples (OpenBLAS, BLIS, Netlib BLAS, oneMKL, cuBLAS, Strassen variants, Ozaki variants).

**Library paths come from environment variables.** The bundled configs set `LIB_PATH` from variables such as `$(OPENBLAS_SO_PATH)` or `$(STRASSEN_SO_PATH)`. For the paper's implementations, `paper_artifact/artifact_env.sh` builds the in-repo libraries and exports all of these for you; see [Reproducing the Paper's Results](#reproducing-the-papers-results).

To add a new implementation: copy any existing file, set `DGEMM_IMPL_NAME`, and point `LIB_PATH`/`LDFLAGS` at your `.so`.

### Sweep config (`config_files/common.mk`)

Controls the parameter sweep shared across all four tests.

| Variable | Purpose |
|---|---|
| `LOG2_MIN_DIM` / `LOG2_MAX_DIM` | Parameterizes the sweep of dimensions according to pseudocode below |
| `LOG2_MIN_SCALING_FACTOR` / `LOG2_MAX_SCALING_FACTOR` / `LOG2_INC_SCALING_FACTOR` | Parameterizes the sweep of scaling factors according to pseudocode below |
| `REFERENCE_GEMM` | `1` = double-precision reference, `2` = long-double reference |
| `DUMP_A_B` | `1` = also write `A` and `B` to disk |
| `VERBOSE` | `1` = print `A`, `B`, and `C` to stdout |

```
for ( int d = LOG2_MIN_DIM; d <= LOG2_MAX_DIM; ++d ){
    // A and B have shape (2^d) x (2^d)
    ...
    for ( int s = LOG2_MIN_SCALING_FACTOR; s <= LOG2_MAX_SCALING_FACTOR; s += LOG2_INC_SCALING_FACTOR ){
        // entries in A and B span the orders of 2^-s to 2^s (note that LOG2_INC_SCALING_FACTOR must be >0)
        ...
        // execute DGEMM under test
        ...
}
```

---

## Running the Tests

```bash
# Run all tests
make grade DGEMM_CONFIG_MK=...

# Run individual tests
make run_test1 DGEMM_CONFIG_MK=...
make run_test2 DGEMM_CONFIG_MK=...
make run_test3 DGEMM_CONFIG_MK=...
make run_test4 DGEMM_CONFIG_MK=...
```

Test 4 permutes the contraction dimension (`INNER_PERMUTE=10`) by default. Pass `OUTER_PERMUTE=<k>` on the command line to permute the outer dimensions instead; results then go to `test2b_w_outer_permute/`.

### Grading

`make grade` runs all four tests and prints a letter grade based on whether tests 1–3 pass:

| Test | Passes when |
|---|---|
| Test 1 | 100% of target values are recovered in every (dimension, scale) cell |
| Test 2 | max componentwise f_A(n) < n in every cell |
| Test 3 | max componentwise f_B(n) < n² in every cell |
| Test 4 | no threshold defined yet; reported but not graded |

- **Grade A**: tests 1 and 2 both pass
- **Grade B**: test 3 passes (but tests 1 and 2 do not both pass)
- **Grade C**: otherwise

Failing cells are listed on stdout.

### Figures

Figures are automatically written to `results/figures/<input_type>_<impl>.png`.

- **test1**: single heatmap — percentage of target values recovered (0–100%, `Reds_r` colormap)
- **test2 / test3 / test4**: line plot (one line per scale factor, log-log axes, with reference curves such as f_A(n) = n or f_B(n) = n²) + heatmap of the scalar max metric

Rerunning a test overwrites its raw data under `results/raw_data/`, but figures are **not** overwritten. If `<input_type>_<impl>.png` already exists, the new figure is written as `<input_type>_<impl>-1.png`, then `-2.png`, and so on.

---

## Reproducing the Paper's Results

Everything for the paper lives in `paper_artifact/`. Run all commands from the repo root.

### 1. Install the libraries

Each script downloads and builds one library into `submodules/`, pinned to the version used in the paper:

| Script | Library | Version | Notes |
|---|---|---|---|
| `paper_artifact/install_openblas.sh` | OpenBLAS | 0.3.30 | |
| `paper_artifact/install_blis.sh` | BLIS | 2.0 | |
| `paper_artifact/install_netlib_blas.sh` | Netlib reference BLAS (from Reference-LAPACK) | 3.12.1 | |
| `paper_artifact/install_ozimmu.sh` | ozIMMU (Ozaki scheme I) | commit `08eea92` | needs cuBLAS (`CUDA_HOME` set) |
| `paper_artifact/install_gemmul8.sh` | GEMMul8 (Ozaki scheme II) | 2.0.10 | needs cuBLAS (`CUDA_HOME` set) |

cuBLAS itself is not installed by these scripts. `paper_artifact/resolve_cublas.sh` finds `libcublas.so` under `$CUDA_HOME`, in either a standard CUDA Toolkit or an NVIDIA HPC SDK layout. The naive triple-loop and Strassen libraries are built from `src/` automatically in the next step.

Also do the [one-time setup](#one-time-setup) for the Python plotting environment.

### 2. Run the demo scripts

Each demo script first sources `paper_artifact/artifact_env.sh`, which:

- pins OpenMP (`OMP_NUM_THREADS=64`, `OMP_PROC_BIND=close`, `OMP_PLACES=cores`);
- builds the in-repo libraries;
- exports every `*_SO_PATH` the DGEMM configs need, with a warning for any library it cannot find.

The script then runs each subtest against each implementation and prints a summary table:

| Script | Subtests (`paper_artifact/demo_test_configs/`) | Implementations |
|---|---|---|
| `paper_artifact/demo_test1_series.sh` | `test1a`, `test1b`, `test1c` | naive, Ozaki I, Ozaki II, Strassen, Strassen + outer scaling, Strassen + outer scaling + zeroing |
| `paper_artifact/demo_test2_series.sh` | `test2a`, `test2b`, `test2c` | naive, Ozaki I (± inner scaling), Ozaki II (± inner scaling), Strassen (± inner scaling) |
| `paper_artifact/demo_test3.sh` | `test3` | naive, Ozaki I, Ozaki II, Strassen, Strassen + outer scaling |
| `paper_artifact/demo_test4_series.sh` | `test4a` (outer permute), `test4b` (inner permute) | naive, Ozaki I, Ozaki II, Strassen, Strassen + outer scaling |

```bash
./paper_artifact/demo_test1_series.sh
./paper_artifact/demo_test2_series.sh
./paper_artifact/demo_test3.sh
./paper_artifact/demo_test4_series.sh
```

The demo subtest configs each run a single 32×32 problem (`LOG2_MIN_DIM = LOG2_MAX_DIM = 5`) at one scaling factor, with `DUMP_A_B=1` so the input matrices are saved too.

### 3. Outputs

- **Summary tables**: `results/figures/<testN>_summary_table.txt` (also printed to stdout), with one row per implementation and one column per subtest.
- **Per-implementation figures**: `results/figures/<subtest>_<impl>.png`, as described in [Running the Tests](#running-the-tests).
- **Cross-implementation plots** for tests 2 and 3, showing each implementation at its largest scaling factor. The demo scripts do not produce these; run them after a full sweep:

  ```bash
  .venv/bin/python3 scripts/plot_results_test_2_3_across_impls.py results/raw_data/test2c [--exclude IMPL ...]
  .venv/bin/python3 scripts/plot_results_test_2_3_across_impls.py results/raw_data/test3
  ```

  These write `results/figures/<input_type>_across_impls.png`.

### Running a single subtest by hand

On this branch the `Makefile` accepts an optional `TEST_CONFIG_MK`, which selects a subtest variant and overrides the sweep in `config_files/common.mk`:

```bash
source paper_artifact/artifact_env.sh
make run_test1 DGEMM_CONFIG_MK=config_files/dgemm_configs/strassen.mk \
               TEST_CONFIG_MK=paper_artifact/demo_test_configs/test1a.mk
```

---

## Description of Tests

The harness has four test binaries, each targeting a different class of difficult input.

- **Test 1** : Inputs are largely sparse rows and columns whose nonzero entries span an extreme dynamic range, arranged so that each targeted output entry has a single, exactly-known tiny value hidden among contributions that cancel to exact zero. Stresses whether an implementation can recover small target values rather than losing them to absorption by far larger magnitudes. Referred to in the output structure on disk as `test1c`.

- **Test 2** : Rank-structured inputs with entries spanning a wide dynamic range and randomized sign patterns, so that each output entry is formed by heavy cancellation among positive and negative terms of very different sizes. Stresses accuracy under catastrophic cancellation combined with wide dynamic range. Referred to in the output structure on disk as `test2c`.

- **Test 3** : Entrywise-positive inputs whose rows and columns are scaled to span a wide range of magnitudes, so each dot product accumulates terms of widely varying size with no cancellation. Stresses accumulation accuracy across large magnitude spreads — whether small contributions survive when summed alongside dominant ones. Referred to in the output structure on disk as `test3`.

- **Test 4** : Inputs whose entries span an extreme dynamic range while the true products remain benign; the contraction dimension is randomly reordered across ten permutations and the worst relative error is reported. Stresses consistency of accuracy under reordering of the summation — sensitivity to accumulation order and internal blocking. Referred to in the output structure on disk as `test2b_w_inner_permute`.

---

## Output structure

```
results/
├── raw_data/
│   ├── test1c/
│   │   ├── <DGEMM_IMPL_NAME>/scl<s>/m<m>_n<n>_k<k>/
│   │   │   └── values.fp64                      # full C matrix (column-major float64)
│   │   │
│   │   └── target_value_mask/scl<s>/m<m>_n<n>_k<k>/
│   │       └── values.fp64                      # binary mask (cached on first run)
│   │
│   ├── test2c/
│   │   ├── <DGEMM_IMPL_NAME>/scl<s>/m<m>_n<n>_k<k>/
│   │   │   ├── values.fp64                      # full C matrix (column-major float64)
│   │   │   └── max_f_of_n.fp64                  # f_A(n) error metric
│   │   │
│   │   ├── C_ref/scl<s>/m<m>_n<n>_k<k>/
│   │   │   └── values.fp128                     # reference (high-precision, cached)
│   │   │
│   │   └── absA_absB_product/scl<s>/m<m>_n<n>_k<k>/
│   │       └── values.fp128                     # scale factor for computation of f_A(n) (cached)
│   │
│   ├── test3/
│   │   ├── <DGEMM_IMPL_NAME>/scl<s>/m<m>_n<n>_k<k>/
│   │   │   ├── values.fp64                      # full C matrix (column-major float64)
│   │   │   └── max_f_of_n.fp64                  # f_B(n) error metric
│   │   │
│   │   ├── C_ref/scl<s>/m<m>_n<n>_k<k>/
│   │   │   └── values.fp128                     # reference (high-precision, cached)
│   │   │
│   │   └── rowmax_absA_colmax_absB_product/scl<s>/m<m>_n<n>_k<k>/
│   │       └── values.fp128                     # scale factor for computation of f_B(n) (cached)
│   │
│   └── test2b_w_inner_permute/
│       └── <DGEMM_IMPL_NAME>/scl<s>/m<m>_n<n>_k<k>/
│           ├── values.fp64                      # full C matrix (column-major float64)
│           └── max_rel_error.fp64               # relative error metric
│
└── figures/
    ├── test1c_<impl>.png                        # heatmap (% of target recovered); reruns add -1, -2, ...
    ├── test2c_<impl>.png                        # line plot + heatmap
    ├── test3_<impl>.png                         # line plot + heatmap
    └── test2b_w_inner_permute_<impl>.png        # line plot + heatmap
```

**Cached reference data**: `C_ref`, `target_value_mask`, `absA_absB_product`, and `rowmax_absA_colmax_absB_product` are computed once and reused automatically across implementations.