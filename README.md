# rust-compressor

`rust-compressor` is a small Rust command-line utility that compresses a source file into a Gzip file using the `flate2` crate.

## Features

- Compresses a single input file to a single output file
- Uses Gzip compression via `flate2`
- Prints original file size, compressed file size, and elapsed time

## Requirements

- Rust 1.XX or newer (compatible with Rust 2024 edition)
- `cargo` build tool

## Build

```bash
cargo build --release
```

## Run

```bash
cargo run -- <source-file> <target-file>
```

Example:

```bash
cargo run -- source_file target_file
```

## Notes

- The tool expects exactly two arguments: the path to the source file and the path to the output compressed file.
- If the arguments are missing or incorrect, it prints a usage message and exits.
- The output file is written in Gzip format.
