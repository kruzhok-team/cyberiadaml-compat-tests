# CyberiadaML-GraphML 1.0 — Document Validator Specification

Companion to `CyberiadaML-GraphML-1.0-TESTING-SPEC.md` (v1.13) and
`CyberiadaML-GraphML-1.0-TEST-CATALOG.md` (v1.17). Specifies `cgmlval` — the standalone validator
implementing the catalog's document layers L1–L4 and the canonical dump used as the reference
output format by the later test harness.

**Document version:** 1.15 (2026-12-15), the rules `arch-reference` and `arch-mark` (§9);
1.14 (2026-12-14), the architecture rules and dump implemented (§9);
1.13 (2026-12-14), the §9 dump order with the hand examples (the levels
in their document order); 1.12 (2026-12-13), the architecture documents (§9, specified); 1.11
(2026-10-26)

## 1. Purpose

`cgmlval` checks a single CGML document bottom-up through the four catalog layers and reports
findings tied to the requirement identifiers `CGML-<clause>-<n>` of the testing specification.
After a document passes L1–L4 it can emit the canonical dump — the stable textual projection of
the document model that the catalog's type-A tests compare against.

The tool is pure Python 3 (standard library only), runnable in place:

    python3 -m cgmlval validate diagram.graphml

This document closes two open items of the test catalog (§5):

- **L2 tooling.** The catalog assumed an XSD/`xmllint` stack. XSD 1.0 cannot express the
  key-dependent content of the CGML tag tree (`data` content depends on its `key` attribute), and
  the validator must not require external tooling. L2 is therefore implemented as an internal
  walker over declarative tables transcribing the testing specification §2.8.1 tag tree. A RELAX
  NG schema of the same structure now exists in `schema/`: RELAX NG has no Unique Particle
  Attribution rule and does express key-dependent content. It is a reference artefact
  transcribed from the standard, not generated from these tables, and `cgmlval` does not read
  it. Its base profile encodes the ERROR-level constraints and its strict profile the rest of
  the standard; `schema/README.md` carries the measurement and the reasons for what no schema
  can reach.
- **Canonical dump format.** Defined normatively in §7 below.

Out of scope (later phases): the test corpus F-MIN…F-FIELD-* and its reference dumps, the
integration harness and implementation drivers, per-profile certification reports.

## 2. Architecture

```
     cli.py                    xmlload.py                tagtree.py
    +----------------+        +----------------+        +----------------+
    |   validate /   | -file->|   L1: bytes,   | -tree->|  L2: tag tree  |
    |   dump / rules |        |   XML parse    |        |     walker     |
    +----------------+        +----------------+        +----------------+
            |                         |                         |
            | run                     | findings                | findings
            v                         v                         v
    +----------------+        +----------------+        +----------------+
    |    rules.py    |        |    model.py    | -model>|  checks_l3.py  |
    |   registry +   | -----> |    builder     |        |  checks_l4.py  |
    |     gating     |        | (actions, meta)|        |  checks_fa.py  |
    +----------------+        +----------------+        | checks_arch.py |
            |                         |                 +----------------+
            | verdict                 | model                   | findings
            |                         |                         v
            v                         v                 +----------------+
    +----------------+        +----------------+        |  findings.py   |
    |  requirements  |        |    dump.py     |        |  text / JSON   |
    | CGML-* mapping |        | (L1-L4 clean)  |        |    reports     |
    +----------------+        +----------------+        +----------------+
```

- `cli.py` — argument parsing and the three subcommands; delegates to the layer runner.
- `xmlload.py` — L1: byte-level checks (encoding, declaration) and the well-formedness parse
  producing a position-annotated element tree.
- `tagtree.py` — L2: declarative admissible-tag-tree tables (testing spec §2.8.1) and the
  recursive walker checking tag placement, child order, first-key constraints and geometry
  sub-tag shapes.
- `model.py` — builds the document model from an L2-clean tree; uses `actions.py` (§6.8 behaviour
  text) and `meta.py` (§6.9 parameter text). Building records, it does not judge — rules do.
- `checks_l3.py`, `checks_l4.py` — value rules over the tree and integrity rules over the model.
- `checks_fa.py` — the EXT-FA rules (testing spec §2.9), L3 and L4; every rule returns at once
  unless the model is an FA document (`Document.is_fa`: the metadata parameter `type` is `fa`).
  `alphabet.py` parses the `FA_INPUT*`/`FA_OUTPUT*` bodies and translates the restricted regular
  expressions of `CGML-FA-4-2` into Python patterns for the membership rule.
- `checks_arch.py` — the EXT-ARCH rules (testing spec §2.10, specified in §9), L2–L4; every
  rule returns at once unless the model is an architecture (`Document.is_architecture`: the
  `gFormat` value).
- `rules.py`, `requirements.py`, `findings.py` — the rule registry with layer gating, the
  requirement table, and finding collection/rendering.
- `dump.py` — the canonical dump writer; runs only on a document with no L1–L4 errors.

## 3. Command line interface

    python3 -m cgmlval validate [--strict] [--json] [--dialect lapki] FILE...
    python3 -m cgmlval dump [--json] [--dialect lapki] FILE
    python3 -m cgmlval rules [--json]

Exit codes: `0` — no errors (dump emitted); `1` — errors found (with `--strict`: errors or
warnings); `2` — usage or input/output failure.

Text finding line:

    file.graphml:12:5: ERROR CGML-5.4-2 [L3] gFormat value must be "Cyberiada-GraphML-1.0" (at /graphml/data[key=gFormat])

`--json` emits one object per file: `{"file", "verdict", "layers_run", "findings": [{"rule",
"req", "layer", "severity", "message", "line", "column", "path"}]}`. `dump` prints the
validation report and exits `1` instead of dumping when the document has errors. `rules` lists
the registry: check name, requirement, layer, level, profile, severity, title.

When source positions are unavailable the `line:column` part is omitted and only the element
path locates the finding.

`--dialect lapki` runs the repair pass of `CyberiadaML-GraphML-1.0-LAPKI-DIALECT.md` between L1
and L2 (`cgmlval/dialect.py`). Its findings are layer `0` WARNINGs under the ids `LAPKI-D<n>`,
kept in a table of their own (`DIALECT_REQUIREMENTS`) outside the requirement audits; the
pass does not appear in `layers_run`, and the harness never uses it.

## 4. Validation pipeline

Layers run in order L1 → L2 → L3 → L4. An **error** at layer N stops the layers above N (the
report names the layers not evaluated); warnings never gate. The severity of every check is
fixed at registration:

| Severity | Assigned to | Effect |
|---|---|---|
| ERROR | MUST violations the catalog marks "rejected" | fails validation, gates higher layers |
| WARNING | catalog "rejected or reported" rows; SHOULD deviations | reported; fails only under `--strict` |
| INFO | MAY-level observations (e.g. edge-id template) | reported |

`--strict` changes the exit code only — the report text is identical with and without it.

Warning-level rows include: non-UTF-8 encoding, `edgedefault` other than `directed`, edge tags
not in a trailing block, non-empty `dRegion`/`dCollapsed` marker values, reserved `fork`/`join`
vertices, `transitionOrder` values, and the geometry-kind and geometry-mode consistency rows of
§7.2. INFO-level rows include the edge-id template and the absence of an initial pseudostate in a
state machine (`CGML-6.4-4-2`: the standard admits intermediate documents, §1). The registry holds
151 standard rules: 114 ERROR, 17 WARNING, 20 INFO (L1 7, L2 29, L3 64, L4 51), 18 of them the
EXT-FA rules and 23 the EXT-ARCH rules, plus the 16 Lapki dialect rules of L0.

## 5. Rules and requirement mapping

Every check registers with the rule registry:

    @rule("gformat-value", req="CGML-5.4-2", layer=3, severity=ERROR,
          title='gFormat value must be "Cyberiada-GraphML-1.0"')

- The rule name identifies the check; `req` names the requirement the finding is reported
  under (a requirement may have several rules); `also=(...)` names further requirements the same
  check covers without a second report — `unique-ids` also covers `CGML-5.7-1`, `graph-in-graph`
  covers `CGML-6.1-6`, `key-usage` covers `CGML-9.2-4`, `color-value` covers `CGML-9.2-1` and
  `CGML-9.2-3`, `markup-usage` covers `CGML-9.3-1`. Level (MUST/SHOULD/MAY) and profile come
  from the requirement table, never duplicated in the rule.
- L1 and L2 are each implemented as one walker emitting findings under several registered rule
  names; such names register without a callable so listing and coverage audit still see them.
- `requirements.py` transcribes all requirement identifiers of the testing specification with
  level, senses, profile and a scope class: `validator` (checkable on a document — the union of
  the catalog's L1–L4 rows), `integration` (implementation behaviour, INT layer), `write-only`
  ([W]-sense only), `pending` (checkable, rule not implemented yet — none at present). The
  self-test suite parses the specification rows (`tests/spec_rows.py`: sub-rows inherit the
  level and senses of their enclosing row, a group row takes the union of its sub-rows) and
  asserts that the table lists exactly those rows with the same level and senses, that every
  `validator`-scoped requirement has at least one rule and one fixture, and that no rule cites a
  requirement outside the validator scope.
- The EXT-FA rules (`fa-*`, testing spec §2.9) are ordinary L3/L4 ERROR rules gated by the
  document itself: they report nothing unless `CGML_META` carries `type/ fa`. The gate rule
  `fa-type` (`CGML-FA-5-1`) registers without a callable — the recognition is the model's.
  L3: `fa-event-propagation`, `fa-state-behaviour`, `fa-initial-transition`,
  `fa-transition-label`, `fa-transition-action`, `fa-symbol-reserved`, `fa-alphabet-syntax`.
  L4: `fa-single-machine`, `fa-element-set`, `fa-composite`, `fa-composite-initial`,
  `fa-deterministic`, `fa-top-initial` (also `CGML-6.4-4-1`, `CGML-6.4-4-2`),
  `fa-final-top-level`, `fa-eof-final`, `fa-alphabet-comments`, `fa-alphabet-membership`.

## 6. Document model

Built after L2 passes. Element kinds mirror the standard's Table 2:

- `Document` — format string, key declarations, state machines, resolved metadata,
  geometry mode;
- `StateMachine` — id, name, formal name, geometry, children, transitions, comment links;
- children: `State` (regions, actions), `Vertex` (kind per Table 3), `Comment` (informal/formal,
  verbatim body), `SubmachineState` (reference); `Region` holds nested children;
- `Transition` — endpoints, actions, polyline, source/target points, label geometry, color;
  `CommentLink` — endpoints, pivot, chunk;
- geometry values `Point(x, y)` and `Rect(x, y, width, height)`, real numbers.

An edge whose first data key is `dPivot` is a comment link; any other edge is a transition.

**Behaviour text (§6.8).** `dData` splits into blocks on blank lines. A block is either an
internal-behaviour block (`entry/`, `exit/`, `do/`) or an event block `Event [Guard]/ Behaviour`.
The `/` separator — the first `/` followed by a space, a newline or the end of the text — may be
omitted only when the block has no behaviour lines. In a **node** the header is the block's first
line; behaviour lines without the separator on it are reported. In a **transition** the header is
the block text up to and including the first line carrying the separator, and when no line
carries one the whole block is the header and the label has no behaviour (the standard's own §6.8
edge example: event name on one line, guard on the next). The event name is preserved verbatim
(platform syntax is not validated), but it must not be one of the reserved words `entry`, `exit`,
`do`, `propagate`, `block`, `defer`, `else` (`CGML-6.8-4-1`; `ANY` and `UNKNOWN` pass). The event
parameters `propagate` and `block` are recognized directly before the separator (after the guard
when present) and require a non-empty event name (`CGML-6.8-5-2`); `defer` directly after it, only
in a node block and as the whole behaviour — a `defer` on a transition or followed by behaviour is
reported (`CGML-6.8-5-1`). A second `entry/`, `exit/` or `do/` block in one node is reported
(`CGML-6.8-3-1`). The parser tags each error with the rule that reports it. The guard is the last unescaped `[`…`]` pair at the end of the remaining header; `\[` and
`\]` inside it denote literal brackets; the guard `else` is recognized. An empty event name is
accepted both in a node block and in a transition, where it denotes a completion transition
(ПНСТ 984-2024 3.31), with or without guard and behaviour. Remaining block lines are behaviour lines, order preserved. An empty
`dData` is zero blocks. Resolved ambiguity: one optional space is consumed after the header's
closing `/`, none is required.

**Metadata text (§6.9).** The `dData` of a formal comment splits into chunks on blank lines;
each chunk is `name/ value` — the name up to the first `/`, spaces and tabs around the `/`
trimmed (§6.9.2), the rest of the chunk (including continuation lines) is the value. The same
grammar parses `CGML_COMPONENT` bodies (§10.3): the comment name is `CGML_COMPONENT`, one space
and a formal identifier unique among the components of its state machine (the same component may
be defined in several machines; the ids of the comment nodes are unique in the whole document,
§5.9); the `type` parameter is mandatory.
Parameter order is preserved in the model; a non-Latin or repeated parameter name is an error at
L3.

**Alphabet text (EXT-FA §4).** The body of a formal comment named `FA_INPUT`, `FA_OUTPUT`,
`FA_INPUT_RE` or `FA_OUTPUT_RE` splits into lines; each line is one symbol (plain comments) or
one restricted regular expression (`_RE` comments). The restricted grammar is translated to a
Python pattern applied with `fullmatch`: a literal character, an escape `\c` for one of
`. [ ] - { } , ? ( ) | \`, `.` (any printable non-space character), a range class `[a-z]`
(ranges and single characters, escapes inside), a group `( … | … )`, and the quantifiers `?`,
`{n}`, `{n,m}` (no spaces) after an atom; `*`, `+`, `^`, `$` and any other construct are errors
(`CGML-FA-4-2`). Membership of a symbol (`CGML-FA-4-3`) is a match of any line; the reserved
strings of `CGML-FA-3.4-3` are never members. Blank lines and lines of spaces are errors.

## 7. Canonical dump format

Normative for reference dumps of the later phases. Line-oriented UTF-8 text, two-space
indentation, one logical item per line. Deterministic: the same model always renders the same
bytes.

- First line: `cgml-canonical-dump 1`.
- Strings are double-quoted; escapes: `\\`, `\"`, `\n`, `\t`, `\r`, `\u00XX` for other control
  characters; all other characters (including non-ASCII) verbatim.
- Numbers render as fixed two-decimal text (`%.2f`, round-half-even), `-0.00` normalized to
  `0.00` — the textual form of the catalog's 0.01 coordinate tolerance.
- Ordering: state machines and every element container sort by id (byte order); transitions and
  comment links sort by (source, target, id); behaviour blocks keep document order (their order
  is semantic); metadata parameters sort by name with `standardVersion` first.
- Key declarations and data-key order are not dumped: a document relying on the appendix Б
  defaults and its explicitly-declared twin produce identical dumps.
- Absent optional values are omitted. The resolved values of `geometry`, `transitionOrder`,
  `eventPropagation` and comment markup are materialized in the header/element lines (an informal
  comment shows the resolved default, a formal one only its own key); the raw metadata parameters
  are also listed.
- Formal comment bodies dump verbatim as one quoted string, except the `CGML_META` body whose
  parameters are already listed under `meta:`; state and transition behaviour dumps as parsed
  blocks.

Example:

```
cgml-canonical-dump 1
format: "Cyberiada-GraphML-1.0"
geometry-mode: short
transition-order: actionFirst
event-propagation: block
meta:
  param "standardVersion": "1.0"
  param "geometry": "short"
state-machine "g1":
  name: "Мигалка"
  geometry: rect 0.00 0.00 400.00 300.00
  comment "cMeta" formal:
    name: "CGML_META"
  state "n1":
    name: "Off"
    action entry:
      do: "LED.off()"
    geometry: rect 20.00 40.50 120.00 60.00
    region "n1:":
      state "n1a":
        name: "Deep Off"
        geometry: rect 10.00 10.00 80.00 30.00
  vertex "v0" initial:
    geometry: point 10.00 10.00
  transition "v0-n1#1": "v0" -> "n1"
  transition "n1-n1#1": "n1" -> "n1"
    action event "TIMER(100)" propagate guard "cnt > 0":
      do: "blink()"
      do: "cnt -= 1"
    label-geometry: point 60.00 33.00
```

Further element lines follow the same `key: value` shape: `formal-name:`, `color:`, `markup:`,
`collapsed`, `submachine "id" ref "…"`, `polyline: point … point …`, `source-point:` /
`target-point:`, `comment-link "id": "src" -> "dst" pivot "dName" chunk "…"`. An `else` guard
renders as `guard "else"`; escaped guard brackets render re-escaped (`\[`, `\]`) inside the
quoted guard.

## 8. Self-tests

The validator's own suite (pytest, `tests/`) contains: table-driven unit tests of the two text
parsers; per-rule accept/reject pairs derived from a single minimal base document with exactly
one mutation per rejection case; end-to-end dumps of complete example documents compared against
hand-written expected dumps (derived from the standard, frozen, never regenerated to make a test
pass); the registry-coverage audit of §5; and a report-only smoke run over the sample corpora of
the sibling repositories.

## 9. Architecture documents (EXT-ARCH)

A document whose `gFormat` is `Cyberiada-GraphML-Architecture-1.0` (`docs/ARCH-extension.md`)
is an architecture. `cgmlval` judges every document by its `gFormat`, so it needs no option to
read one; `CGML-5.4-2` admits the value. The rules of the state machines (the §2.4 rows of the
testing spec: machines, states, pseudostates, transitions) do not run on an architecture, the
`arch-*` rules run on nothing else. The XML layer, the keys, the comments and the geometry
values keep their rules, except the edge id template of the transitions (`CGML-5.8-2`); the
Lapki dialect pass (§3) leaves an architecture untouched.

```
 graphml ── gFormat Cyberiada-GraphML-Architecture-1.0, keys
   graph (the root, no dStateMachine)
     node  CGML_META (dNote formal)                     Comment
     node  element: dName, dData records, dGeometry rect Element
       graph <id>:   node dVertex port, dName, point     Port
     node  junction: dVertex junction, point             Junction
     node  level: dName, dData level/ time/, rect        Level
       graph <id>:   elements, junctions                 (the level's children)
     node  comment (dNote)                               Comment
     edge  port|junction -> port|junction, label/        Connection
     edge  dPivot ...                                    CommentLink
```

**L2.** The tag tree of §2.8.1 with these changes: the root graph carries no `dStateMachine`;
a node of the root or of a level is a comment (`dNote` first), a vertex (`dVertex` first) or a
node with `dName` and `dData`; the nested graph of an element holds `port` vertices only, the
nested graph of a level elements, junctions and comments; edges are children of the root only.
The keys `dStateMachine`, `dRegion`, `dSubmachineState`, `dCollapsed`, `dFormalName` are
errors (`CGML-ARCH-3.1-3`).

**Model.** `Document.is_architecture` is set from `gFormat`; the document holds one
`Architecture` instead of state machines:

- `Architecture` — the metadata (`CGML_META`), the elements, the levels, the junctions, the
  comments in document order, the connections and the comment links;
- `Element` — id, name (`dName`), the records, rect, the ports;
- `Port` — id, name, point; `Junction` — id, point;
- `Level` — id, name, the records, rect, its elements, junctions and comments;
- `Connection` — id, source, target, the records (`label/`), polyline, source and target
  points, label geometry, color; `CommentLink` as in §6.

A node of the root or of a level with `dName` and `dData` is a level when its first record is
`level/`, otherwise an element. The records are the §6.9 grammar of the `CGML_META` and
`CGML_COMPONENT` bodies: `name/ value` chunks separated by an empty line, the order preserved.

**Rules.** ERROR unless marked; the gate `arch-format` (`CGML-ARCH-3.1-1`) registers without a
callable, like `fa-type`.

| Layer | Rule | Requirement |
|---|---|---|
| L2 | `arch-keys`, `arch-edge-placement` | 3.1-3, 3.2-2 |
| L3 | `arch-element-name`, `arch-element-type`, `arch-record-names`, `arch-vertex-kind`, `arch-junction-geometry`, `arch-connection-data`, `arch-run`, `arch-reference`, `arch-level-time` | 4.1-1, 4.1-2, 4.1-3, 5-1, 5.2-1, 6-2, 8-1, 10-1, 9-2 |
| L3 | `arch-meta-params`, `arch-formal-comments` (WARNING) | 3.3-2, 11-2 |
| L4 | `arch-single-root`, `arch-meta`, `arch-element-unique`, `arch-ports`, `arch-port-names`, `arch-connection-ends`, `arch-levels`, `arch-mark`, `arch-comment-subjects` | 3.2-1, 3.3-1, 4.1-1, 5.1-1, 5.1-2, 6-1, 9-1, 9-4, 11-1 |
| L4 | `arch-edge-order`, `arch-port-border` (WARNING) | 3.2-3, 5.1-3 |

The requirement numbers are `CGML-ARCH-<n>`. The examples of `fixtures/arch/` are in
`manifest.json`; a document with a SHOULD finding (`X-ARCH-3.3-2-*`, `X-ARCH-11-2-*`) is a
positive with a `report` key: valid, warned for that requirement, and kept on a round trip.

**Dump.** The §7 format with an `architecture:` block in place of the state machines. The levels
come first in their document order (it is semantic, `CGML-ARCH-9-3`); the other nodes of the
root or of a level (elements, junctions, comments) sort by id together, as the children of a
state machine do, and the ports of an element by id; connections and comment links sort by
(source, target, id); the records keep their document order, as the behaviour blocks do:

```
cgml-canonical-dump 1
format: "Cyberiada-GraphML-Architecture-1.0"
geometry-mode: short
meta:
  param "geometry": "short"
  param "name": "Вольтметр-регистратор"
  param "platform": "ArduinoUno"
architecture:
  element "R1":
    name: "R1"
    record "type": "resistor"
    record "R": "22 kOhm"
    geometry: rect 120.00 65.00 80.00 30.00
    port "R1:1":
      name: "1"
    port "R1:2":
      name: "2"
  junction "j1":
    geometry: point 245.00 80.00
  comment "nMeta" formal:
    name: "CGML_META"
  connection "w2": "R1:2" -> "j1"
```

A level dumps as `level "id":` with its name, records, geometry and children; a connection's
`label/` as `record "label": "…"`, its geometry with the §7 transition lines.
