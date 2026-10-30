# 7z format notes

The reader accepts multiple files, separate folders, and solid substreams. Each folder must have one Copy, LZMA1, or LZMA2 coder with one input and one output stream. Encoded file tables, UTF-16 names, empty files/directories, permissions, and modification times are supported.

The parser checks stream counts and sizes, file/folder mapping, header boundaries, and defined CRCs. The decoded byte budget covers all folders. LZMA decoder memory is capped at 128 MiB. A solid folder uses an anonymous temporary file so extraction does not decompress the same block for each file. The cache retains the current folder only.

Encryption, multiple volumes, coder/filter chains, anti-items, and Unix special-file records are unsupported. Listing alone does not read file data or prove that its CRC is correct. Extraction may retain successful earlier members if a later file fails.

## Validation

Six checked-in fixtures were written and tested by the 7-Zip CLI: Copy, LZMA1, and LZMA2 with solid mode enabled and disabled. They include Unicode names, empty files, directories, permissions, and timestamps. Another multi-file fixture was written and read with libarchive and includes an encoded file table.

Regressions exercise path, memory, short-read, and repeated-data-open paths, CRC failures, malformed sizes and counts, and aggregate decoded limits. The C suites and 47 Python cases passed normally and under ASan/UBSan. The earlier 46-case sanitizer suite also passed as an unprivileged user. A separate 300-case malformed-input audit completed without sanitizer failures. These checks do not cover every possible 7z archive.

The implementation follows the [7-Zip format description](https://github.com/ip7z/7zip/blob/main/DOC/7zFormat.txt). Source fixtures and regeneration commands are in the [tests directory](https://github.com/cupidthecat/cupidarchive/tree/main/tests).

Known 7z per-file property arrays are budgeted against their declared file count, capped at the 64 MiB header limit. A 10,000-empty-file regression covers file tables larger than the default per-property extra-data allowance. Unknown properties retain the configured extra-data limit.
