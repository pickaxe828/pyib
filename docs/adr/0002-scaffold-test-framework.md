# Use a temporary scaffold test framework for whole-module runs

Whole-module runs of unmodified upstream test files currently fail on `import unittest` and `test.support`, which transitively pull in large parts of the stdlib that pyib cannot compile yet. We decided to compile upstream test files against a pyib-owned scaffold of `unittest` and `test.support` (cross-checked against upstream `unittest` under CPython) and replace each scaffold source file manually with the upstream original once pyib can compile it, while keeping whole-program compilation intact.

## Considered Options

- **Wait until upstream `unittest` and `test.support` compile unmodified:** Maximally faithful from day one, but blocks all whole-module runs behind a large compiler and stdlib backlog before any baseline can start growing.
- **Add a separate-compilation library mode to avoid recompiling the framework per test:** Would speed up whole-module runs, but undermines pyib's whole-program compilation design (call-site type inference, whole-program global joins, small-set dispatch) and would test a different code path than the standalone executables users ship.
- **Automatic fallback from upstream files to scaffold:** Would silently swap the framework beneath the gate on unrelated compiler commits and risk cross-machine divergence.

## Consequences

- Every scaffold API must be cross-checked against upstream `unittest` under CPython so the scaffold cannot mask behavioural mismatches.
- Each replacement of a scaffold file with its upstream counterpart happens in an explicit, reviewed commit after the audit marks that upstream file ready.
- Gate speed will rely on running baseline IDs only, parallel execution, and executable caching rather than prebuilt libraries (static or shared).
