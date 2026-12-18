# pyib

pyib compiles a subset of Python to native code without embedding CPython. CPython is the behavioural oracle: within the supported domain, a compiled program must behave as CPython would.

## Compatibility against upstream CPython

**Upstream corpus**:
The complete, unmodified CPython source distribution at one pinned release, used as the source of upstream tests.
_Avoid_: CPython checkout, test tree

**Upstream test**:
Any test definition in any test file of the upstream corpus, including those outside `Lib/test`.
_Avoid_: CPython test, regression test (which means only `Lib/test`)

**Reference run**:
Running an upstream test under the pinned CPython to establish the expected outcome.
_Avoid_: baseline run, golden run

**Probe**:
A single upstream test method body, extracted and run on its own with its assertions rewritten as plain checks.
_Avoid_: snippet, adapted test

**Whole-module run**:
Compiling an unmodified upstream test file with pyib and running all of its tests, through the real test framework.
_Avoid_: full run, module probe

**Configuration**:
One pairing of a frontend (source or bytecode) with an execution mode (AOT executable or JIT) that pyib uses to compile and run a program.
_Avoid_: mode (which means only AOT or JIT), variant

**Scaffold**:
A pyib-owned stand-in for part of the upstream test framework, which exists only until pyib can compile the upstream original.
_Avoid_: shim, mock unittest

**Native pass**:
An upstream test whose pyib-compiled result matches its reference run and that completes its assertions.
_Avoid_: pass (on its own), success

**Gap**:
An in-scope upstream test that is not a native pass: pyib refuses it, fails it, skips it, or gives a different outcome.
_Avoid_: failure (too narrow), bug

**Out-of-scope test**:
An upstream test that skips itself because it checks a CPython implementation detail and pyib does not identify as CPython.
_Avoid_: skipped test (a skip under pyib alone is a gap)

**Baseline**:
The checked-in list of upstream tests that are required to be native passes. A regression is any test on it that stops being a native pass.
_Avoid_: allowlist, expected failures

**Audit**:
A periodic measurement of every upstream test against pyib, which reports outcomes and fails nothing.
_Avoid_: gate (the gate is the baseline check)

## Snapshot tests

**Snapshot test**:
A check that compares output pyib alone defines (output CPython has no opinion on) against a checked-in, human-reviewed copy of it. It never stands in for a reference run as the expected behaviour of a compiled program.
_Avoid_: golden test, approval test, expectation file

**IR snapshot**:
A packed export of pyib's lowered IR, taken for offline analysis. It is a data artifact, not a test, and is distinct from a snapshot test of emitted LLVM IR.
_Avoid_: snapshot (on its own), pysnap test
