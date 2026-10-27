`checksum_summary.py` is a command-line utility and importable Python module designed to verify and update CRC32 checksums in ULTRA experiment summary XML files. It ensures that summaries generated or modified outside the C++ pipeline remain valid and consistent.

The utility performs the following tasks:

- **text-preserving verification**. Computes and checks the CRC32 checksum (ISO 3309 / IEEE 802.3 polynomial matching ULTRA's C++ implementation) while preserving file formatting and whitespace;
- **text-preserving checksum update**. Recalculates and updates the `<checksum>` value directly within existing XML files, outputting to standard output or modifying files in place;
- **canonical XML signing**. Provides helper functions (`sign_etree_xml`) used by programmatic tools such as `merge_summary.py`.

## Usage

### Verify a summary file
```shell
python3 checksum_summary.py verify summary.xml
```
Prints `OK` and exits with code 0 if the checksum matches; prints `INVALID` and exits with code 3 otherwise.

### Fix or update a checksum
Print the updated XML to standard output:
```shell
python3 checksum_summary.py fix summary.xml
```

Update the file in place:
```shell
python3 checksum_summary.py fix --in-place summary.xml
```
