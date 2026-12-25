# CyberiadaML-GraphML Standard Compatibility Tests

This repository contains the set of specifications and tools for checking
CyberiadaML GraphML standard compatibilty of libraries and tools.

See the and PNST 984-2024 and PNST 1044-2025 Russian national standard documents for
details. The standard document are stated in the `docs/PNST_984-2024.md` and the
`docs/PNST_1044-2025.md` files. The deterministic finite automaton extension of the
standards (ПРИМС:КА, the `EXT-FA` profile) is stated in `docs/FA-extension.md`.
The architecture document dialect `Cyberiada-GraphML-Architecture-1.0` is drafted in
`docs/ARCH-extension.md` (experimental); its `EXT-ARCH` profile is in the testing documents
below, checked by `cgmlval` on the examples of `fixtures/arch/`.
The base standards of the platform, PNST 982-2024 (general principles) and PNST 983-2024
(terms and definitions), are stated in the `docs/PNST_982-2024.md` and the
`docs/PNST_983-2024.md` files (first drafts).

## Documentation

* `CyberiadaML-GraphML-1.0-TESTING-SPEC.md` - the testing specification: what must be
  checked, requirement identifiers, conformance profiles;
* `CyberiadaML-GraphML-1.0-TEST-CATALOG.md` - the conformance test catalog: the layered
  validation procedure and the test list;
* `CyberiadaML-GraphML-1.0-VALIDATOR-SPEC.md` - the document validator specification:
  the `cgmlval` tool and the canonical dump format;
* `CyberiadaML-GraphML-1.0-HARNESS-SPEC.md` - the compatibility harness specification:
  the fixture corpus, the library driver contract and the conformance report.
* `CyberiadaML-GraphML-1.0-LAPKI-DIALECT.md` - the pre-standard Lapki dialect (informative):
  its patterns, the repairs of a non-strict reader and the dialect corpus.
* `schema/README.md` - the RELAX NG schema of the document structure and the
  measurement of how much of the standard a schema can carry.

The Russian versions of the `CyberiadaML-GraphML-1.0-*` specifications, in the terms of the
PNST documents, are in the files of the same names with the `-ru` suffix (e.g.
`CyberiadaML-GraphML-1.0-TESTING-SPEC-ru.md`).

## Usage

The `cgmlval` validator runs on Python 3 (stdlib only) from the repository root:

    python3 -m cgmlval validate [--strict] [--json] [--dialect lapki] FILE...
    python3 -m cgmlval dump [--json] [--dialect lapki] FILE
    python3 -m cgmlval rules [--json]

`validate` checks documents through the layers L1 (XML), L2 (tag tree),
L3 (attributes and values) and L4 (document integrity); an error at a layer
stops the layers above it. Exit code 0 means no errors; `--strict` also fails
on warnings. `dump` prints the canonical dump of a valid document (the golden
file format of the test catalog); `rules` lists the registered checks with
their requirement identifiers. `--dialect lapki` repairs the pre-standard Lapki
dialect before L2 and reports each repair as a `LAPKI-D<n>` finding (see the
dialect specification). The dialect corpus `fixtures/dialect/lapki/` is collected
and recorded with `tools/dialect_corpus.py collect|record`.

## The compatibility harness

The `intharness` runner compares the CGML libraries against the fixture corpus in
`fixtures/` through per-library drivers in `drivers/` (see the harness specification):

    python3 -m intharness run                              # writes report.json
    python3 -m intharness report --out-dir results/<date>  # summary + per-library defect reports

The report renders the summary `REPORT.md` and one defect report per library
into `results/<date>/` (generated, not tracked); the stable defect ids are
curated in `defects.json`. The `pp` driver (libcyberiadamlpp) needs the `CyberiadaML`
Python binding on `PYTHONPATH`. The cyberiadaml-js driver requires a one-time
`npm install && npm run build` in the library checkout; the C# driver a
user-local .NET SDK 8 (`~/.dotnet`) and a one-time
`dotnet build -c Release drivers/cs`.

## Tests

The validator's own test suite runs with pytest:

    python3 -m pytest tests/ -q

It covers the two text grammars (behaviour and metadata), each validation
layer with accept/reject document pairs, the canonical dump against the
hand-written expected dumps in `tests/examples/`, the registry-vs-requirements
coverage audit, and a report-only smoke run over the sample corpora of the
sibling repositories (skipped when absent).

Copyright (c) Alexey Fedoseev aleksey@fedoseev.net, 2026.

The code is distributed under the GNU Public License (version 3), the documentation -- under
the GNU Free Documentation License (version 1.3). The `cgmlval` validator is also
distributed under the GNU Lesser General Public License (version 3) as the standard-compliant
cores of cyberiadaml-py (`cyberiadaml_py/core`) and cyberiadaml-js (`src/core`).
