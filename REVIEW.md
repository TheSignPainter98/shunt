# Comprehensive Code Review

## ⛔ Critical Security & Correctness Issues

### 1. `shunt/compat.yue` - Shell Injection Vulnerabilities
- **L-114** (`fs.makeDir`): Calls `os.execute "mkdir -p '#{path}'"` by directly interpolating an unvalidated `path`.
- **L-120** (`fs.list`): Calls `ls -1 '#{dir}'`. While there is a check `assert (not dir\match "'")`, it only blocks single quotes. Malicious inputs like `; rm -rf /` or `| curl attacker.com` will bypass the check and execute arbitrary shell commands.
- **Recommendation**: Use `fs.makeDir` via the native API or strictly tokenize arguments for `os.execute`.

### 2. `shunt/clap.yue` - Global Variable Leak
- **L-10**: Comment explicitly states `local * does not cover exports`. However, the subsequent `local` declarations for `Flag`, `Param`, and `Subcommand` are **never used** to mask the exports. `Flag`, `Param`, and `Subcommand` are injected into the global namespace, creating accidental global pollution.

### 3. `shunt/logger.yue` - Silently Ignored Return
- **L-78**: Calls the result of `os.remove "#{LOG_DIR}/#{log_to_delete}"` but does not capture the boolean return value. If `os.remove` fails (e.g., permissions denied), the log rotation will silently fail silently without the developer knowing.

### 4. `shunt/logger.yue` - Race Condition
- **L-56 to L-72** (`write_to_log`): `setup_done` is a global boolean checked without synchronization. In a multi-coroutine environment (e.g., CC: Tweaked), multiple coroutines attempting to log simultaneously could trigger `setup_logs!` multiple times or cause IO handle conflicts.

## ⚠️ High-Risk / Over-Engineering

### 5. `shunt/quicktype.yue` - Runtime Type-Checking VM
- **L-600+** (`F`, `parse`, `check`): This module implements a complete recursive descent parser, bytecode compiler, and virtual machine for type checking.
- Every function wrapped in `F '(...)'` executes a tiny VM interpreter loop on *every single call*. This is an extreme performance anti-pattern.
- **Recommendation**: Either move this to compile-time (YueScript macros) or use standard `type()` checks. A custom VM for runtime types violates YAGNI and adds massive overhead.

### 6. `shunt/quicktype.yue` - Inefficient Table Hashing
- **L-1200+** (`Hasher.write`): When hashing a table, it iterates all key-value pairs into an array, then calls `table.sort entries` (O(N log N) complexity). Hashing large, highly nested tables will be excruciatingly slow.

### 7. `shunt/clap.yue` - Text Formatting Boilerplate
- **L-266 to L-340** (`_help_message`): Manually implements text wrapping, padding, and alignment for the CLI usage manual. It calculates character counts, word-wraps lines to terminal width (80), and dynamically pads strings. This is hundreds of lines of pure formatting boilerplate that should be abstracted or simplified.

### 8. `shunt/writelite.yue` - Broken Transaction Reads
- **L-978** (`Transaction._read_all!` / `_read_amount!`): Explicitly contains the error: `'reading from dirty transactions is not yet supported'`. Any code that writes to a `Writelite` file and then attempts to `read` from it within the same transaction will immediately crash. This is a fundamental broken path in the library.

## 🔍 Medium Issues & Code Hygiene

### 9. `shunt/writelite.yue` - Custom Hash Algorithm
- The `Hasher` class implements a bespoke rolling hash (`@_current *= num; @_current %= MAX_HASH`). Standard checksums (CRC32, FNV-1a) are preferred for data integrity to avoid edge cases and ensure cross-platform compatibility.

### 10. `shunt/state.yue` - Unsafe Recursion
- **L-113** (`validate_transitions`): The `dfs` function is a recursive depth-first search. For state machines with deep transition chains, this will inevitably blow Lua's call stack. It should be an iterative loop with a `stack` table.

### 11. `shunt/spec.yue` - Dangerous Test Harness
- **L-60**: Overrides the global `print` function: `global print = (...) -> ...`. Any code under test that relies on standard `print` for I/O will be silently broken during test execution.

### 12. `shunt/cmd/args.yue` - Unused Imports
- **L-3**: `import 'shunt.clap' as :ArgParser, :Flag, :Param, :Subcommand`. These are used, but they are never re-exported or stored in a local module binding. All logic for these classes sits in `shunt/clap.yue`, which means `shunt/args.yue` is entirely dependent on side-effects and module loading order.

### 13. `shunt/compat.yue` - Ugly Fallbacks
- **L-32 to L-47**: The `unpack` fallback manually defines arguments `e1` through `e10` via destructure. It is highly unidiomatic and should just rely on `table.unpack`.

### 14. `shunt/execute.yue` - Incomplete Sanitization
- **L-17**: `if cmd_part\match '["\']+` checks for quotes, but it fails to escape or block shell metacharacters like `|`, `&`, `;`, or `$`, which can still execute unintended commands.

## 📚 Docs Preprocessor (Rust)

### 15. `docs/mdbook-shunt/src/lib.rs` - Markdown Destructive Parsing
- **L-50**: Parses a chapter into `pulldown_cmark` events and serializes it back using `pulldown_cmark_to_cmark`. This normalizes the Markdown, destroying original formatting, comments, and exact whitespace layouts.

### 16. `docs/mdbook-shunt/src/directives/state_spec.rs` - Brittle Regex Parsing
- **L-30 to L-40**: Uses hardcoded Regex strings (e.g., `ADD_STATE_TRANSITION_LINE`) to parse `.yue` source files line-by-line. This assumes the source code is formatted perfectly. A developer formatting their state machine across wrapped lines will silently break the documentation output.

### 17. `docs/mdbook-shunt/src/directives/types.rs` - Fragile State Machine
- **L-80+**: The `TypeDeclarations` iterator uses a manual state machine (`Searching`, `ParsingMultiLine`) that relies on exact string matching (`START_SET_DATA_TYPE_LINE`, `END_SET_DATA_TYPE_LINE`). Extremely fragile to code style changes.

### 18. `shunt/toml.yue` - Incomplete TOML Decoder
- **L-14**: Comment explicitly admits the decoder does *not* support: "Quotes in strings, Non-literal strings, Inline tables, Inline arrays." A TOML decoder lacking basic syntax support is practically unusable for complex configs.

## Summary
- **Security**: `shunt/compat.yue` allows shell injection. (`shunt/execute.yue`) is missing shell metachar checks.
- **Over-engineering**: `shunt/quicktype.yue` contains a custom VM for runtime type checking. It is massively over-engineered and performs dangerously at runtime.
- **Fragility**: The documentation preprocessor uses exact regex line-matching on source files.
- **Bugs**: `writelite.yue` explicitly errors if you try to `read` from a dirty transaction. `clap.yue` leaks globals despite comments saying they won't.
- **Performance**: `quicktype.yue`'s table hashing is O(N log N) due to sorting.

## Immediate Priority
1. Patch shell injection in `compat.yue`.
2. Stop the custom VM in `quicktype.yue`.
3. Fix `writelite.yue` transaction read errors.
4. Sanitize global variable leakage in `clap.yue`.
