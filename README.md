# NAPM-Repo

Package repository for [NAPM](https://github.com/vaccreate/NAPM-Project).

## Structure

    packages/
    └── hello.tar.gz

Each package is a `.tar.gz` containing:

    <pkg>/
    └── bin/
        └── <executable>

## Adding a package

1. Build the binary for Android ARM64 (Android 24+).
2. Pack it:

    mkdir -p <pkg>/bin
    cp <binary> <pkg>/bin/<pkg>
    chmod +x <pkg>/bin/<pkg>
    tar -czf packages/<pkg>.tar.gz <pkg>/

3. Commit and push `packages/<pkg>.tar.gz`.

## Usage

    napm install <pkg>

The package is downloaded from:

    https://raw.githubusercontent.com/vaccreate/NAPM-Repo-sha1/main/packages/<pkg>.tar.gz

## License

WTFPL — do what the fuck you want to.
