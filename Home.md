# CupidArchive

CupidArchive is a C library for listing and extracting archive contents. It uses zlib, libbz2, and liblzma as compression backends.

## Build and test

Install a C compiler, Make, zlib, bzip2, and xz development headers. Tests also require Python 3 and GNU tar.

```sh
make
make test
```

The build tracks compiler flags so normal and sanitizer objects are rebuilt when the configuration changes. Include `cupidarchive.h` and link `libcupidarchive.a` with `-lz -lbz2 -llzma`.

## Formats

| Format | Supported behavior |
| --- | --- |
| TAR | USTAR, GNU long names/links, PAX global/local records, and old GNU/PAX 0.0/0.1/1.0 sparse data |
| ZIP | Store and Deflate, ZIP64, CRC/size checks, central-directory parsing, and local-header recovery |
| 7z | Multiple files and folders, solid substreams, and Copy/LZMA1/LZMA2 data; encoded file tables and Unicode names |
| gzip, bzip2, xz | Standalone compressed files or wrappers around archives; concatenated members are decoded together |

7z encryption, multiple volumes, coder/filter chains, anti-items, and Unix special-file entries remain unsupported. ZIP encrypted entries and Unix symlink interpretation are also unsupported.

ZIP recovery handles descriptors with or without signatures and with 32- or 64-bit sizes. It checks CRCs, sizes, and record boundaries while enforcing decoded limits. A present but malformed end record is an error; a missing central directory permits recovery of complete local entries.

## Reader use

Use `arc_open_path` or `arc_open_stream`, iterate with `arc_next`, and release each returned entry with `arc_entry_free`. Open the current entry through `arc_open_data`, or discard it with `arc_skip_data`. Close data handles before advancing or closing the reader, then call `arc_close`.

A successful `arc_open_stream` reader owns its input stream. If opening fails, the caller retains the stream.

`arc_format(reader)` reports the detected decoded container. A ZIP wrapped in gzip is `ARC_FORMAT_ZIP`; a standalone gzip file is `ARC_FORMAT_COMPRESSED`. The query returns `ARC_FORMAT_UNKNOWN` for a null reader.

Standalone compressed entries use `size = 0` for unknown length. Read until EOF to obtain all decoded bytes. A single gzip or xz member's footer does not establish the total for concatenated input.

## Extraction and limits

Extraction traverses destination parents through directory descriptors and rejects symlink ancestors. Regular files are staged beside the destination and renamed after reads and metadata updates succeed. Failed member writes retain existing destinations. Sparse holes and forward TAR hardlinks are supported. Directory permissions and times are restored after children, with the newest duplicate entry taking precedence.

Permissions and timestamps are preserved; ownership is not restored. Successful earlier members remain if a later member fails.

Use `ArcLimits` to bound entry counts, names, extension metadata, decoded bytes, and path depth. A zero field selects its default. Decoded data defaults to a 1 GiB limit.

See the [source README](https://github.com/cupidthecat/cupidarchive#readme) for the API and validation details.


## Multi-file 7z

Each file maps to a decoded substream in a folder. Copy, LZMA1, and LZMA2 folders can contain consecutive files in a solid block or store files in separate folders. Empty file and directory records use no data substream.

Opening data in a solid folder decodes that folder into an anonymous temporary file, validates its defined folder CRC, and reuses the result for consecutive file entries. Each returned data stream is bounded to its file and verifies any defined file CRC. The configured decoded limit applies to the total across folders. Close a data stream before advancing to another entry.

Listing metadata does not validate file contents. Unsupported coder/filter chains and special-file entries fail explicitly. See the [7z format notes](SevenZip) for coverage and limits.


The [full reference](Reference) contains the detailed material moved out of the source README.

- [Development](Development): build, test, format, and snapshot update workflow.
