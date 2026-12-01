`merge_summary.py` is a small command-line utility designed to merge two ULTRA experiment summaries into a single consolidated XML report. It is useful when multiple independent batches of runs need to be aggregated while preserving statistical consistency and maintaining compatibility with the C++ tools in the ULTRA framework.

The script performs the following tasks:

- **XML parsing and validation**. It loads two `<ultra>` XML files, extracts their `<summary>` blocks, verifies that required tags exist, and collects all relevant metrics (run count, elapsed time, success rate, optional `<threshold>`, distribution statistics, best solution information, solution list, and `<run_measurements>`);
- **threshold verification**. When `<threshold>` is present, both summaries must have identical thresholds (the script exits with an error on mismatch);
- **statistical merging**. The utility recomputes: the combined number of runs, the total elapsed time, the run-weighted success rate, the pooled mean fitness, the _unbiased_ pooled standard deviation using the same formula as the C++ implementation. This ensures that merged statistics are mathematically correct and consistent across runs;
- **best-solution and run-measurement merging**. The script selects the globally best solution, offsets run indices from the second file (in `<best>`, `<solutions>`, and `<run_measurements>`), and orders merged `<run_measurements>` best-first;
- **checksum generation (CRC32)**. The utility mirrors the C++ checksum logic: a `<checksum>` tag is temporarily set to zero, the XML is serialised, the CRC32 checksum (ISO 3309 / IEEE 802.3 polynomial) is computed using Python's `zlib.crc32`, which matches the C++ implementation, the checksum is injected back into the final XML output;
- **output**. The final signed XML is written to the file or directory indicated on the command line. When merging directories, matching `*.summary.xml` files are merged while files present in only one input directory are copied (or preserved during in-place merges).

## Usage
Merge two summary files:
```shell
python3 merge_summary.py summary1.xml summary2.xml merged.xml
```

Merge two directories of `*.summary.xml` files:
```shell
python3 merge_summary.py dir1/ dir2/ merged_dir/
```