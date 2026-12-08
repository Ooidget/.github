Ooidget is an open specification for interactive UI, from a single knob to an entire application window. A component
is written once as data and is meant to render consistently across platforms.

An *ooid* is a grain that grows in layers around a nucleus. An Ooidget component is built as layers around its state.

[Website](https://ooidget.org) · [Specification](https://ooidget.org/spec) ·
[How the repositories fit together](https://github.com/Ooidget/ooidget-spec/blob/main/ARCHITECTURE.md)

## Repositories

| Repository | What it is |
|---|---|
| [ooidget-spec](https://github.com/Ooidget/ooidget-spec) | Conformance suite, extension registry, and examples |
| [ooidget-core](https://github.com/Ooidget/ooidget-core) | Headless reference core in C++20, which turns components into a draw list |
| [ooidget-native](https://github.com/Ooidget/ooidget-native) | Desktop host for Windows, macOS, and Linux, with a C API |
| [ooidget-web](https://github.com/Ooidget/ooidget-web) | Web runtime that runs the core as WebAssembly and draws SVG |
| [ooidget-swift](https://github.com/Ooidget/ooidget-swift) | Swift apps over the desktop host |
| [ooidget-mcp](https://github.com/Ooidget/ooidget-mcp) | MCP server library and program for Ooidget applications |
| [ooidget-website](https://github.com/Ooidget/ooidget-website) | Source of ooidget.org, including the specification text |

All repositories are MIT licensed.
