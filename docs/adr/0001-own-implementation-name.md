# Identify pyib with its own `sys.implementation.name`

When running unmodified upstream tests from the CPython upstream corpus, many tests check CPython-specific implementation details (reference counts, `sys.getsizeof`, bytecode layout) guarded by `@support.cpython_only`, `check_impl_detail()`, or `sys.implementation.name`. We decided that pyib will report its own implementation name (`"pyib"`) rather than `"cpython"`, so those guards self-skip as out-of-scope tests and libraries fall back to their pure-Python paths instead of assuming CPython C extensions or ABI internals.

## Considered Options

- **Report `"cpython"`:** Runs implementation-detail tests and surfaces them as gaps. Rejected because pyib does not promise CPython object layouts, reference counting, or C-extension ABI compatibility, so those failures would be permanent noise rather than actionable gaps.

## Consequences

- Out-of-scope tests are reported separately from native passes and gaps in the audit, while any test that passes under CPython and skips under pyib for another reason remains a gap.
- Any library that accepts only a hardcoded set of implementation names will fail and be tracked as a gap.
