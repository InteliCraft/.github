# InteliCraft

**InteliCraft** is an IDE that recreates the look and feel of IntelliJ IDEA
Community's New UI (Islands Dark and Light) natively in Rust, on
[gpui-kit](https://crates.io/crates/gpui-kit). There's no JVM: language
support comes from LSP servers and tree-sitter, and extensions are
WebAssembly components.

## Repositories

- **[editor](https://github.com/InteliCraft/editor)**: the IDE itself.
  - The Islands frame, editor, Project, Structure and Problems views, Search
    Everywhere and Settings.
  - A terminal on Ghostty's libghostty-vt, Git (Commit, Log, diffs, branches)
    and run configurations.
  - The debugger is in progress.
  - Its looks are checked pixel by pixel against IntelliJ.

## Extensions

Extensions are WebAssembly components built against the editor's WIT
interfaces. Each extension lives in its own repository. Once the index exists,
the extension index will get its own repository here too: to list a
third-party extension, you'll open a pull request against it.

## License

InteliCraft's own code is dual-licensed under MIT or Apache-2.0, at your
option. Material imported from IntelliJ IDEA Community is Apache-2.0, and the
bundled fonts are OFL-1.1.
