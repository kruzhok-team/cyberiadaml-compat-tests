# CyberiadaML-GraphML 1.0 — Conformance Test Catalog

Companion to `CyberiadaML-GraphML-1.0-TESTING-SPEC.md` (v1.13). Enumerates the tests required to
check every requirement of the testing specification and organizes the testing procedure into
validation layers built on widely available tools. Implementation of these tests on the
available libraries is planned separately.

**Document version:** 1.18 (2026-12-25), the `F-FINAL`, `F-TERMINATE`, `F-ANY-UNKNOWN` fixtures; 1.17
(2026-12-15), the systems and their boundary ports, the level of a whole
diagram; 1.16 (2026-12-14), the EXT-ARCH examples in the manifest (the `report`
documents with hand dumps); 1.15 (2026-12-14), the EXT-ARCH documents written by hand
(`fixtures/arch/`, the rules pending); 1.14 (2026-12-13), the EXT-ARCH tests specified; 1.13 (2026-10-26)

## 1. Testing layers

A CGML document is checked bottom-up through four validation layers. Each layer relies on a
standard, widely available tool class, catches its own class of faults, and is a precondition for
the next: a document failing layer N is not examined at layers above N. Implementation
(integration) testing — how libraries and tools read, write, and round-trip documents — sits on
top of the four document layers and reuses their fixtures.

| Layer | Name | What is checked | Tooling |
|---|---|---|---|
| **L1** | XML compatibility | well-formed XML; UTF-8 encoding and declaration; character escaping; XML comments tolerance | any standard XML parser (`xmllint --noout`, expat, libxml2, `fast-xml-parser`, `xml.etree`) |
| **L2** | Document structure | GraphML skeleton; the CGML tag tree (spec 2.8.1): admissible tags, their nesting and order; geometry sub-tags | the `cgmlval` tag tree walker (validator spec §2), cross-checked by the RELAX NG schema `schema/cgml-1.0.rnc` covering the whole layer (`jing -c`) |
| **L3** | Attributes and values | key declarations (spec 2.8.2); attribute presence and formats; enumerated values (`gFormat`, `dVertex`, `dNote`, geometry mode, colors, markup); identifier and formal-name syntax; `dData` and metadata text syntax | rule-based validation over the parsed tree: Schematron / XPath assertions / small rule scripts |
| **L4** | Document integrity | cross-element consistency: identifier uniqueness, edge endpoint resolution, name uniqueness, element-count constraints, metadata presence, geometry-mode consistency, reference resolution | custom integrity checker (graph analysis over the parsed document) |
| **INT** | Integration | implementations under test: parse (A), reject (X), write (W), round-trip (RT) against the layered fixtures and golden models | test harness driving the implementations |

Design rules that follow from the layering:

- every **invalid fixture** carries exactly one fault, assigned to exactly one layer — so a
  failure names both the violated requirement and the layer where detection belongs;
- an implementation may legitimately detect a fault at a lower layer than listed (e.g. reject an
  L3 fault while parsing), but must not *accept* a document that carries a fault at or below the
  layer it claims to validate;
- L1–L4 are also the blueprint of the suite's own standalone document validator: L1–L2 come
  almost for free from existing XML tooling, only L3–L4 require CGML-specific code.

## 2. Conventions

**Test identifiers**: `T-<clause>-<req>.<k>` — e.g. `T-5.4-1.2` is the 2nd test of requirement
`CGML-5.4-1`. Every test row names the requirement it checks and the layer it belongs to; every
requirement of the spec is covered by at least one test.

**Test types**

| Type | Meaning | Pass criterion |
|---|---|---|
| **A** (accept) | implementation parses a valid fixture | no error; canonical projection equals the fixture's golden model |
| **X** (reject) | implementation reads an invalid fixture | error/rejection reported; no crash or hang |
| **W** (write) | implementation writes a document (usually via round-trip parse→write) | output independently passes layers L1–L4 |
| **RT** (round-trip) | parse → write → parse | canonical projection preserved (equality level per §2.1) |
| **I** (informational) | SHOULD/MAY-level behavior | recorded in the report as warning/info, never a failure |

**Golden-file convention**: each type-A test compares the implementation's parse result,
projected to a stable textual canonical dump, against a golden file stored next to the fixture
(`<fixture>.expected.txt`). Golden files are derived from the standard by hand, reviewed once,
then frozen; no implementation output is ever used as the source of a golden file.

### 2.1 Equality levels for round-trips

| Level | Meaning | Used for |
|---|---|---|
| `identical` | same structure, same identifiers, same geometry | RT within one implementation when no id regeneration is documented |
| `equal` | same structure and names, ids may differ | default RT acceptance |
| `isomorphic` | same graph shape; names/actions may differ | diagnostic only, never a pass |

Coordinate comparison policy: geometry values compare with a documented tolerance (rounding to
0.01 by default) — implementations may legitimately round or reformat coordinates, so exact
floating-point equality is not portable.

### 2.2 Shared fixtures

Single-fault mutation principle: every invalid fixture differs from a valid base in exactly one
respect, named in its test row.

| Fixture | Content |
|---|---|
| `F-MIN` | minimal CORE document: `graphml` + `gFormat` + Appendix Б key block + one SM (`dStateMachine`, `dName`, `CGML_META` with `standardVersion/ 1.0`) + initial pseudostate + one state + one transition |
| `F-EMPTY-SM` | document whose single SM contains no elements (valid; INFO `CGML-6.4-4-2`: no initial pseudostate) |
| `F-TWO` | `F-MIN` + second state and transition with trigger/guard/behavior |
| `F-FINAL`, `F-TERMINATE` | `F-TWO` + a final state; a terminate pseudostate |
| `F-ANY-UNKNOWN` | `F-TWO` with the events `ANY` and `UNKNOWN` |
| `F-HIER` | composite state with one region, child states, child transitions at top level |
| `F-REGIONS` | composite state with two regions (ids `p0-0:`/`p0-1:`), an initial in each, a named entry point in the first region |
| `F-REGIONS-IDS` | `F-REGIONS` with the region ids `p0:1`/`p0:2` (any 5.9 id, not only the colon suffix) |
| `F-MULTI` | two state machines at top level |
| `F-GEO-S` | `F-TWO` with `geometry/ short` and full base geometry on all elements, incl. negative and fractional coordinates |
| `F-GEO-F` | `F-GEO-S` with `geometry/ full`, edge polylines, source/target points, label rects, a self-loop with polyline |
| `F-FLAT` | flattened-hierarchy document: states whose ids encode former nesting (`n0::n1`), no composite nodes |
| `F-EXT-C` | EXT-COMPLETENESS features: submachine, histories, entry/exit points, collapsed composite, comment link to transition |
| `F-EXT-LINK-GEO` | `geometry/ full` comment links with geometry: to a node (source and target points, one with a polyline), to a transition (the target point on its path, relative to the transition's source), to fragments of a state body and of the transition label — an event, a guard, an action (the source point only) |
| `F-EXT-D` | EXT-DISPLAY features: colors, markup |
| `F-EXT-D-NAMED` | EXT-DISPLAY: CSS colour names `red`, `SteelBlue` (CGML-9.2-3) |
| `F-EXT-P` | EXT-PLATFORM features: formal names, `CGML_COMPONENT` |
| `F-EXT-P-MULTI` | EXT-PLATFORM: the same component `timer1` defined in two state machines by two nodes with their own ids (CGML-10.3-1, CGML-10.3-2) |
| `F-CMT` | comments (informal + formal) with subject links (`dPivot`/`dChunk`) |
| `F-LINKS` | the link subjects of 6.7.2: a state name, a state body fragment, another comment's body, the initial pseudostate and a composite state (whole), a comment inside a region linking a state outside it, the same subject linked twice |
| `F-FA-EXAMPLE` | EXT-FA: the acceptor of `docs/FA-extension.md` figure 2 — `type/ fa`, three states, symbol transitions, an `EOF` transition to the final state |
| `F-FA-MEALY` | EXT-FA: the Mealy inverter (figure 3) — one state, two self-loops with one-line actions, `EOF` |
| `F-FA-MOORE` | EXT-FA: the Moore inverter (figure 4) — states with one-line `entry/` output symbols, two `EOF` transitions |
| `F-FA-ALPHABET` | EXT-FA: the Mealy inverter with the declared alphabets — `FA_INPUT` (plain) and `FA_OUTPUT_RE` (restricted regular expressions), both without geometry |
| `F-FA-NESTED` | EXT-FA: a composite state with one region and an initial inside, a parent transition shadowed by a child's transition by the same symbol, an `EOF` transition from a nested state to the top-level final state |
| `F-ARCH-MIN` | EXT-ARCH: the example of `docs/ARCH-extension.md` clause 13 — a board with `serial.baud/` and `run/`, a socket, two resistors, a named pin `in15`, a junction, six wires; ports with and without geometry |
| `F-ARCH-LEVELS` | EXT-ARCH: the levels `scenario` (`time/ 10 ms`) and `reaction` (`time/ 1 ms`), an element and a junction in each, a connection between them, an element outside the levels |
| `F-ARCH-LINKS` | EXT-ARCH: `geometry/ full` — a data link with `label/ CSV`, a polyline, source and target points and a label point; an informal comment linked to an element, a port, a junction, a connection and a level; an element with a record no library knows (`colour/ red`) and `architecture/ robot.graphml` |
| `F-ARCH-SYSTEMS` | EXT-ARCH: no platform; two `system` elements of one document (`architecture/ F-ARCH-INSTRUMENT.graphml`) linked to two computers |
| `F-ARCH-INSTRUMENT` | EXT-ARCH: the document of the systems — `level/` and `time/` in `CGML_META`, two `boundary` elements on a pin net and on the USB port of the board |
| `F-ARCH-VOLTMETER`, `F-ARCH-HSMBOX` | EXT-ARCH: the architectures of the worked project examples (the module 1 instrument of the physics course, hsm-box), written by hand with the examples |
| `F-FIELD-*` | real-world documents collected from the ecosystem (converted legacy diagrams, IDE-produced files, generator examples) — admitted after passing L1–L4 |

**Cross-cutting suites** (run automatically, not listed per requirement):
- `RT-ALL`: every valid fixture round-trips through every writing implementation; canonical model preserved at level `equal` or better.
- `VAL-OUT`: every file written by an implementation passes the L1–L4 validation stack.
- `TOL-EXT`: every CORE-only implementation reads every `F-EXT-*` fixture without error, preserving core content (spec §2.1).
- `GEO-AGNOSTIC`: every geometry-bearing fixture is also read in geometry-ignoring mode where the implementation supports one; the resulting topology must equal the geometry-aware read. Implementations without such a mode: `not-applicable`.
- `FIELD`: every `F-FIELD-*` document is read by every implementation; canonical projections must agree with the golden model.

The `F-ARCH-*` fixtures join `RT-ALL` and `VAL-OUT` for the implementations claiming EXT-ARCH,
read with their architecture option; for the others they are the refusal of `T-ARCH-3.1-2.1`.
They are in `fixtures/arch/` with their hand dumps, the `X-ARCH-*` negatives in
`fixtures/arch/negative/`. The two "reported, kept" documents (`T-ARCH-3.3-2.1`,
`T-ARCH-11-2.1`) are positives of `manifest.json` with a `report` key and hand dumps: valid,
warned, and kept by a round trip.
`F-ARCH-VOLTMETER` and `F-ARCH-HSMBOX` are copies of the project files
(hsm-physics-course `projects/voltmeter/instrument-arch.graphml`, hsm-box
`hsm-box-arch.graphml`).

## 3. Test list by layer

### 3.1 Layer L1 — XML compatibility

| Test | Req | Type | Fixture / action → expectation |
|---|---|---|---|
| T-5.1-1.1 | CGML-5.1-1 | A | `F-MIN` with Cyrillic names/behaviors in UTF-8 → parsed intact |
| T-5.1-1.2 | CGML-5.1-1 | X | `F-MIN` re-encoded UTF-16 (declared) → rejected or reported |
| T-5.1-1.3 | CGML-5.1-1 | W | written output is valid UTF-8 with correct declaration |
| T-5.1-2.1 | CGML-5.1-2 | A | proper root + xmlns → parsed |
| T-5.1-3.1 | CGML-5.1-3 | A | extra namespace attribute on `graphml` → parsed, ignored |
| T-5.2-1.1 | CGML-5.2-1 | A | `dName` = `&quot;Имя&quot;`, guard with `&gt;=` → unescaped values in model |
| T-5.2-1.2 | CGML-5.2-1 | RT | state name containing `< > & " '` → written escaped, re-read identical |
| T-5.3-1.1 | CGML-5.3-1 | A | XML comments inside `graphml`, inside `graph`, inside `node`, between edges → all ignored, parse OK |
| T-6.8-7.1 | CGML-6.8-7 | X | raw `&&` in guard (unescaped `&`) → rejection at XML level |
| T-X-1.1 | — | X | truncated file (unclosed tag); binary junk; empty file (3 variants) → rejected, no crash |

### 3.2 Layer L2 — Document structure (tag tree)

| Test | Req | Type | Fixture / action → expectation |
|---|---|---|---|
| T-5.1-2.2 | CGML-5.1-2 | X | root tag `<graph>` instead of `<graphml>`; missing xmlns → rejected |
| T-5.4-1.1 | CGML-5.4-1 | A | `gFormat` first child of `graphml` → parsed |
| T-5.4-1.2 | CGML-5.4-1 | X | `gFormat` absent → rejected |
| T-5.4-1.3 | CGML-5.4-1 | X | `gFormat` after the `key` block → rejected |
| T-5.4-1.4 | CGML-5.4-1 | W | written documents place `gFormat` first |
| T-5.5-1.1 | CGML-5.5-1 | A | full Appendix Б declaration block before graph structure → parsed |
| T-5.5-1.2 | CGML-5.5-1 | W | written key declarations appear before graph structure |
| T-5.6-3.1 | CGML-5.6-3 | X | subgraph directly inside `graph` (not via node) → rejected |
| T-5.7-2.1 | CGML-5.7-2 | X | `node` as direct child of `graphml` → rejected |
| T-5.7-3.1 | CGML-5.7-3 | A | `F-HIER` node with nested graph → composite state |
| T-5.7-4.1 | CGML-5.7-4 | X | node carrying two marker keys (`dVertex` + `dSubmachineState`; `dNote` + `dVertex`, 2 variants) → rejected |
| T-5.8-3.1 | CGML-5.8-3 | X | edge placed between two nodes → rejected or reported |
| T-5.8-3.2 | CGML-5.8-3 | W | written edges form a single trailing block |
| T-6.1-1.2a | CGML-6.1-1 | X | `dStateMachine` not the first key of the SM graph → rejected |
| T-6.1-4.1 | CGML-6.1-4 | X | data key after first node in SM graph → rejected |
| T-6.1-6.1 | CGML-6.1-6 | X | region `graph` directly under the SM graph → rejected |
| T-6.4-1.1 | CGML-6.4-1 | X | vertex node with `dName` before `dVertex` → rejected |
| T-6.5-1.1 | CGML-6.5-1 | A | `F-HIER` → children attached to composite via region subgraph |
| T-6.5-2.1 | CGML-6.5-2 | A | region graph with empty `dRegion`; node with **two** region subgraphs → parsed (2 fixtures) |
| T-6.5-5.1 | CGML-6.5-5 | X | composite state with two region subgraphs, one without `dRegion` first → rejected |
| T-6.5-5.2 | CGML-6.5-5 | A | `F-REGIONS`, `F-REGIONS-IDS`: two regions each starting with `dRegion` → parsed, round-tripped with the markers kept |
| T-6.5-8.1 | CGML-6.5-8 | X | edge inside region subgraph → rejected |
| T-6.6-1.2a | CGML-6.6-1 | X | `dNote` not the first key of a comment node → rejected |
| T-6.7-1.2 | CGML-6.7-1 | X | `dPivot` not the first key of the link edge → rejected |
| T-8.1-1.4 | CGML-8.1-1 | X | `dSubmachineState` not the first key of the node → rejected |
| T-8.1-2.1 | CGML-8.1-2 | X | submachine subgraph with a data key (`dRegion`); with a plain state inside (2 variants) → rejected |
| T-8.1-3.1 | CGML-8.1-3 | X | `dData` on a submachine state → rejected |
| T-A-1.1 | CGML-appendix-A-1 | X | unknown tag inside `graphml` (`<foo>`) → rejected |
| T-A-1.2 | CGML-appendix-A-1 | X | key on the wrong element kind: `dVertex` on a graph; `dRegion` on a node; `dPivot` on a node (3 variants) → rejected |
| T-A-1.3 | CGML-appendix-A-1 | X | geometry sub-tag misuse: `rect` inside `data<dSourcePoint>` → rejected |
| T-7.2-2.3 | CGML-7.2-2 | X | `rect` missing `width`; `point` missing `y` (2 variants) → rejected |
| T-ARCH-3.1-3.1 | CGML-ARCH-3.1-3 | X | `dStateMachine` on the root graph (`X-ARCH-3.1-3-state-machine-key`); `dRegion` on a level (`X-ARCH-3.1-3-region-key`); `dFormalName` on an element (`X-ARCH-3.1-3-formal-name`) → rejected |
| T-ARCH-3.2-2.1 | CGML-ARCH-3.2-2 | X | an edge inside the nested graph of a level (`X-ARCH-3.2-2-edge-in-level`) → rejected |

### 3.3 Layer L3 — Attributes and values

| Test | Req | Type | Fixture / action → expectation |
|---|---|---|---|
| T-5.4-2.1 | CGML-5.4-2 | X | `gFormat` value `Cyberiada-GraphML-2.0` → rejected |
| T-5.4-2.2 | CGML-5.4-2 | X | empty `gFormat` value → rejected |
| T-5.5-2.1 | CGML-5.5-2 | A | no key block → defaults of Appendix Б applied (doc parses identically to declared twin) |
| T-5.5-3.1 | CGML-5.5-3 | X | `data` tag without `key` attribute → rejected |
| T-5.5-5.1 | CGML-5.5-5 | X | standard key redeclared with `attr.type="int"`; a geometry key declared with `attr.type` (2 variants) → rejected |
| T-5.5-6.1 | CGML-5.5-6 | W | written declarations reproduce appendix Б verbatim → informational (SHOULD) |
| T-5.5-7.1 | CGML-5.5-7 | A | document declaring a custom key `xMine` and using it → parsed, key preserved or ignored |
| T-5.6-4.1 | CGML-5.6-4 | I | written graph ids start with `g`/`G` → informational |
| T-5.6-1.1 | CGML-5.6-1 | X | graph without `id` → rejected |
| T-5.6-1.2 | CGML-5.6-1 | X | `edgedefault="undirected"` → rejected or reported |
| T-5.8-1.1 | CGML-5.8-1 | X | edge missing `source` (or `target`, or `id`, or empty ones — 4 variants) → rejected |
| T-5.8-2.1 | CGML-5.8-2 | I | written edge ids follow `source-target` or `source-target#N` → informational |
| T-5.9-1.1 | CGML-5.9-1 | X | missing `id` on graph/node/edge (3 variants) → rejected |
| T-5.9-2.1 | CGML-5.9-2 | A | ids using `- _ # ! ~` and hierarchical `n0::n1` (`F-FLAT`) → accepted |
| T-5.9-2.2 | CGML-5.9-2 | X | id with space; with `"`; with `\`; with Cyrillic (4 variants) → rejected |
| T-5.9-3.1 | CGML-5.9-3 | A | 256-char id; ids `n1` vs `N1` coexist → accepted, distinct |
| T-5.9-3.2 | CGML-5.9-3 | X | empty id; 257-char id (2 variants) → rejected |
| T-6.1-1.2b | CGML-6.1-1 | X | `dStateMachine` with non-empty value → rejected |
| T-6.4-2.2 | CGML-6.4-2 | X | `dVertex` value `banana` → rejected |
| T-6.6-1.2b | CGML-6.6-1 | X | `dNote` value `casual` → rejected |
| T-6.7-1.3 | CGML-6.7-1 | X | `dPivot` value `dColor` → rejected |
| T-6.7-3.2 | CGML-6.7-3 | X | `dPivot` = `dName` without `dChunk` (`X-6.7-3-no-chunk`); with empty `dChunk` (`X-6.7-3-empty-chunk`) → rejected |
| T-6.8-1.1 | CGML-6.8-1 | A | transition `Trigger [Guard]/ behavior` → trigger/guard/behavior separated correctly |
| T-6.8-1.2 | CGML-6.8-1 | A | empty `dData` → no behavior, no error |
| T-6.8-1.3 | CGML-6.8-1 | A | trigger with guard and empty behavior list; `entry/` with empty body (2 fixtures) → accepted |
| T-6.8-1.4 | CGML-6.8-1 | A | transition label without `/` (no behavior) → accepted, no behavior |
| T-6.8-1.5 | CGML-6.8-1 | A | transition label with event name and guard on separate lines (the standard's §6.8 edge example) → guard recognized |
| T-6.8-1.6 | CGML-6.8-1 | A | `/ act()` in a node block — empty event name → accepted |
| T-6.8-1.7 | CGML-6.8-1 | X | node block with behaviour lines but no `/` → rejected; a single-line `EV` block → accepted |
| T-6.8-1.8 | CGML-6.8-1 | A | completion transition `/ act()` (no event name, no guard) → accepted |
| T-6.8-2.1 | CGML-6.8-2 | A | two blocks split by blank line → two behavior entries |
| T-6.8-3.1 | CGML-6.8-3 | A | `entry/`, `exit/`, `do/` blocks → recognized as the three behavior kinds |
| T-6.8-3.2 | CGML-6.8-3 | A | `entry/` + event + `exit/` blocks in one state (order preserved) → parsed |
| T-6.8-3.3 | CGML-6.8-3-1 | X | a second `entry/` block in one state → rejected |
| T-6.8-4.1 | CGML-6.8-4 | A | exotic event names (dots, arguments `EVENT(b)`, Unicode) → preserved verbatim, not validated |
| T-6.8-4.2 | CGML-6.8-4-1 | X | event named `else` (also `entry`, `exit`, `do`, `defer`; an `entry/` block on a transition) → rejected |
| T-6.8-4.3 | CGML-6.8-4-2 | A | events `ANY` and `UNKNOWN` → accepted |
| T-6.8-5.1 | CGML-6.8-5 | A | `propagate` / `block` directly before the `/` (after the guard when present) → parameters preserved |
| T-6.8-5.2 | CGML-6.8-5 | A | `Event [Guard]/ defer` as an internal transition of a state → defer recognized |
| T-6.8-5.3 | CGML-6.8-5-1 | X | `Event/ defer` on a transition → rejected |
| T-6.8-5.4 | CGML-6.8-5-1 | X | `Event/ defer` followed by behaviour lines → rejected |
| T-6.8-5.5 | CGML-6.8-5-2 | X | `propagate/` or `[g] block/` without an event name → rejected |
| T-8.3-4.1 | CGML-8.3-4 | X | `entryPoint` without `dName` → rejected |
| T-6.8-6.1 | CGML-6.8-6 | A | `[else]` guard → recognized |
| T-6.8-8.1 | CGML-6.8-8 | RT | guard `[Строка.Содержит(\[Пример\])]` → backslash-escaped brackets preserved |
| T-6.9-2.1 | CGML-6.9-2 | A | multi-line parameter value (`description` = three lines); blank-line separation → parsed to pairs |
| T-6.9-2.2 | CGML-6.9-2 | X | parameter name with non-Latin characters → rejected |
| T-6.9-2.3 | CGML-6.9-2 | X | repeated parameter name → rejected |
| T-6.9-2.4 | CGML-6.9-2 | A | `name \t/ \t value` → whitespace around `/` trimmed |
| T-6.9-2-1.1 | CGML-6.9-2-1 | A | multi-line value → preserved with its line breaks |
| T-6.9-2-2.1 | CGML-6.9-2-2 | I | written parameter names are camelCase → informational |
| T-6.9-3.1 | CGML-6.9-3 | X | `standardVersion` missing; value `2.0` (2 variants) → rejected |
| T-6.9-4.1 | CGML-6.9-4-1 | A | `geometry` absent → `none` assumed; `short`; `full` (3 fixtures) |
| T-6.9-4.2 | CGML-6.9-4-1 | X | `geometry/ big` → rejected |
| T-6.9-4.3 | CGML-6.9-4-2 | A | text parameters (platform, name, author, contact, version, target) preserved |
| T-6.9-4.4 | CGML-6.9-4-3 | A | `createdAt` ISO 8601 UTC value preserved |
| T-6.9-4.5 | CGML-6.9-4-4 | A | paired fixtures: explicit `exitFirst` and absent parameter → default `actionFirst` |
| T-6.9-4.6 | CGML-6.9-4-5 | A | paired fixtures: explicit `propagate` and absent parameter → default `block` |
| T-6.9-4.7 | CGML-6.9-4-5 | X | `eventPropagation/ defer` → rejected (valid only per-event in `dData`, cf. CGML-6.8-5) |
| T-6.9-4.8 | CGML-6.9-4-6 | A | `markupLanguage/ markdown` → recorded as document default |
| T-6.9-5.1 | CGML-6.9-5 | A | custom parameter `myParam/ value` → preserved |
| T-7.2-2.1 | CGML-7.2-2 | A | negative and fractional coordinates (incl. high-precision values) → values in model within tolerance |
| T-9.1-1-3-4.1 | CGML-9.1-1-3-4 | X | comment link with `dChunk` carrying `dTargetPoint` → rejected |
| T-9.2-1.1 | CGML-9.2-1 | A | `dColor` on a node and on an edge → parsed |
| T-9.2-2.1 | CGML-9.2-2 | A | `#RRGGBB`, `#RRGGBBAA` → parsed |
| T-9.2-2.2 | CGML-9.2-2 | X | empty `dColor`; `#GG0000`; `xyz` (3 variants) → rejected |
| T-9.2-3.1 | CGML-9.2-3 | A | named colour `red` → accepted |
| T-9.2-4.1 | CGML-9.2-4 | X | `dColor` on the SM graph → rejected |
| T-9.3-1.1 | CGML-9.3-1 | A | `dMarkup` = `markdown` on informal comment; absent → default `plain` |
| T-9.3-1.2 | CGML-9.3-1 | A | `dMarkup` = `markdown` on a formal comment → accepted, dumped as `markup:`; absent → no markup line |
| T-9.3-2.1 | CGML-9.3-2 | X | `dMarkup` on a state; empty on an informal comment (2 variants) → rejected |
| T-9.3-4.1 | CGML-9.3-4 | A | `markupLanguage/ markdown` with a comment carrying `dMarkup` = `plain` → the comment's own value wins |
| T-10.3-1.2 | CGML-10.3-1 | X | `CGML_COMPONENT` comment without `type`; name without the identifier; two comments with the same identifier in one state machine (3 variants) → rejected |
| T-10.3-1.3 | CGML-10.3-1 | A | the same component identifier in two state machines, the comment nodes having different ids → accepted |
| T-10.1-2.1 | CGML-10.1-2 | A | formal names `_x`, `Scan9`, `A_b_1` → accepted |
| T-10.1-2.2 | CGML-10.1-2 | X | formal name starting with digit; containing dash; Cyrillic; empty (4 variants) → rejected |
| T-B-1.1 | CGML-appendix-B-1 | X | standard key redeclared with different `for`/`attr.name` → rejected |
| T-B-1.2 | CGML-appendix-B-1 | A | document declaring only the subset of keys it uses → accepted |
| T-FA-5-1.1 | CGML-FA-5-1 | A | `type/ fa` in `CGML_META` (`F-FA-*`) → the FA rules apply; a document without it → no FA finding |
| T-FA-5-3.1 | CGML-FA-5-3 | X | `eventPropagation/ propagate` in an FA document (`X-FA-5-3-propagate`) → rejected |
| T-FA-3.1-1.1 | CGML-FA-3.1-1 | A | one-line `entry/` output symbols (`F-FA-MOORE`) → accepted |
| T-FA-3.1-1.2 | CGML-FA-3.1-1 | X | a state with an `exit/` block (`X-FA-3.1-1-exit-action`); an `entry/` block with two lines (`X-FA-3.1-1-two-line-entry`) → rejected |
| T-FA-3.2-2.1 | CGML-FA-3.2-2 | X | the initial transition carrying an event (`X-FA-3.2-2-initial-with-event`) → rejected |
| T-FA-3.4-1.1 | CGML-FA-3.4-1 | A | one symbol per transition, `EOF` transitions (`F-FA-EXAMPLE`) → accepted |
| T-FA-3.4-1.2 | CGML-FA-3.4-1 | X | a transition with a guard (`X-FA-3.4-1-guard`); two event blocks (`X-FA-3.4-1-two-events`); an empty event (`X-FA-3.4-1-empty-event`) → rejected |
| T-FA-3.4-2.1 | CGML-FA-3.4-2 | X | a two-line transition action (`X-FA-3.4-2-two-line-action`) → rejected |
| T-FA-3.4-3.1 | CGML-FA-3.4-3 | X | the symbol `ANY` as an event (`X-FA-3.4-3-reserved-symbol`) → rejected |
| T-FA-4-2.1 | CGML-FA-4-2 | A | `FA_OUTPUT_RE` with ranges, counts, a group and an escape (`F-FA-ALPHABET`) → accepted |
| T-FA-4-2.2 | CGML-FA-4-2 | X | `*` in an `FA_INPUT_RE` line (`X-FA-4-2-star-in-regex`) → rejected |
| T-ARCH-3.1-1.1 | CGML-ARCH-3.1-1 | A | `F-ARCH-*` → the architecture rules apply and none of the state machine rules of §2.4; a `Cyberiada-GraphML-1.0` document → no ARCH finding |
| T-ARCH-3.3-2.1 | CGML-ARCH-3.3-2 | X | `standardVersion/ 1.0` in the `CGML_META` of an architecture (`X-ARCH-3.3-2-standard-version`) → reported |
| T-ARCH-4.1-1.1 | CGML-ARCH-4.1-1 | X | the element name `Кнопка` (`X-ARCH-4.1-1-not-formal`) → rejected |
| T-ARCH-4.1-2.1 | CGML-ARCH-4.1-2 | X | the first record `R/ 22 kOhm` (`X-ARCH-4.1-2-type-not-first`); no `dData` (`X-ARCH-4.1-2-no-body`); `type/ push button` (`X-ARCH-4.1-2-type-space`) → rejected |
| T-ARCH-4.1-3.1 | CGML-ARCH-4.1-3 | X | `level/ scenario` in an element (`X-ARCH-4.1-3-reserved`); a record name twice (`X-ARCH-4.1-3-repeated`); `serial.baud.x/ 1` (`X-ARCH-4.1-3-name`) → rejected |
| T-ARCH-4.1-3.2 | CGML-ARCH-4.1-3 | A | `serial.baud/ 9600` on the board (`F-ARCH-MIN`) → accepted |
| T-ARCH-5-1.1 | CGML-ARCH-5-1 | X | a `choice` vertex in an architecture (`X-ARCH-5-1-choice`) → rejected |
| T-ARCH-5.2-1.1 | CGML-ARCH-5.2-1 | X | a junction with a `rect` geometry (`X-ARCH-5.2-1-rect`) → rejected |
| T-ARCH-6-2.1 | CGML-ARCH-6-2 | X | the connection `dData` `CLICK/ go()` (`X-ARCH-6-2-trigger`); `label/ a` and `kind/ wire` (`X-ARCH-6-2-two-records`) → rejected |
| T-ARCH-8-1.1 | CGML-ARCH-8-1 | X | `run/` with an empty value (`X-ARCH-8-1-empty`) → rejected |
| T-ARCH-10-1.2 | CGML-ARCH-10-1 | X | `architecture/` with an empty value (`X-ARCH-10-1-empty`) → rejected |
| T-ARCH-9-2.1 | CGML-ARCH-9-2 | X | `time/ fast`; `time/ 10 kg` (`X-ARCH-9-2-time`, 2 variants) → rejected |
| T-ARCH-11-2.1 | CGML-ARCH-11-2 | X | a `CGML_COMPONENT` comment in an architecture (`X-ARCH-11-2-component`) → reported, kept |

### 3.4 Layer L4 — Document integrity

| Test | Req | Type | Fixture / action → expectation |
|---|---|---|---|
| T-5.5-4.1 | CGML-5.5-4 | X | node with two `dName` data tags → rejected |
| T-5.6-2.2 | CGML-5.6-2 | X | document with zero top-level graphs → rejected |
| T-5.9-4.1 | CGML-5.9-4 | X | same id on two nodes in different SMs; node id equal to region graph id (2 variants) → rejected |
| T-5.9-4.2 | CGML-5.9-4 | X | duplicate edge id → rejected |
| T-5.9-4.3 | CGML-5.9-4 | X | the same component defined in two state machines under one node id → rejected |
| T-6.1-1.1 | CGML-6.1-1 | X | top-level graph without `dStateMachine` → rejected |
| T-6.1-2.1 | CGML-6.1-2 | X | SM without `dName`; with empty `dName`; two SMs with equal names (3 variants) → rejected |
| T-6.2-3.1 | CGML-6.2-3 | X | two sibling states named `A` → rejected |
| T-6.2-3.2 | CGML-6.2-3 | A | same name on different hierarchy levels → accepted |
| T-6.3-2.1 | CGML-6.3-2 | X | edge with nonexistent `source`; `target` in the other SM of `F-MULTI` (2 variants) → rejected |
| T-6.3-2.2 | CGML-6.3-2 | X | edge whose `source` or `target` is the SM graph id itself (2 variants) → rejected |
| T-6.3-4.1 | CGML-6.3-4 | X | two `[else]` transitions from one state → rejected |
| T-6.3-4.2 | CGML-6.3-4 | X | choice with two `[else]` outgoing transitions → rejected |
| T-6.3-5.1 | CGML-6.3-5 | X | edge label geometry while an endpoint node has none (short mode) → rejected or reported |
| T-6.4-4-1.1 | CGML-6.4-4-1 | X | two `initial` on the same level → rejected |
| T-6.4-4-1.2 | CGML-6.4-4-1 | A | `initial` at SM level and inside a region → accepted |
| T-6.4-4-2.1 | CGML-6.4-4-2 | I | state machine without any `initial` (`F-EMPTY-SM`) → valid, INFO reported |
| T-6.2-3.3 | CGML-6.2-3 | A | two sibling comments with the same name → accepted |
| T-6.7-3.3 | CGML-6.7-3 | X | `dChunk` not a substring of the subject's `dName` → rejected |
| T-6.7-3.4 | CGML-6.7-3 | X | `dData` chunk absent from the state's behaviour (`X-6.7-3-chunk-not-in-data`); `dData` link to a pseudostate, which has no body (`X-6.7-3-data-on-vertex`) → rejected |
| T-8.1-1.5 | CGML-8.1-1-1 | X | `dSubmachineState` naming the containing machine → rejected |
| T-8.1-4.1 | CGML-8.1-4 | X | submachine point named `Begin` while the referenced machine defines `Start`/`Done` → rejected |
| T-8.3-5.1 | CGML-8.3-5 | X | entry point inside the second region of a two-region state → rejected |
| T-8.3-5.2 | CGML-8.3-5 | A | `F-REGIONS`: entry point inside the first region of a two-region state → accepted |
| T-6.7-2.1 | CGML-6.7-2 | X | comment link to nonexistent node → rejected |
| T-6.7-2.2 | CGML-6.7-2 | X | link to a node of the other state machine (`X-6.7-2-other-machine`); to the state-machine graph id (`X-6.7-2-sm-target`); to a region graph id (`X-6.7-2-region-target`) → rejected |
| T-6.7-4.1 | CGML-6.7-4 | X | link whose `source` is a state (`X-6.7-4-state-source`); link with `source` = `target` (`X-6.7-4-self-loop`) → rejected |
| T-6.7-6.1 | CGML-6.7-6 | X | link geometry while the comment, the subject node or the commented transition's source has none → reported |
| T-6.9-1.1 | CGML-6.9-1 | X | no `CGML_META` node; meta only in second SM (2 variants) → rejected |
| T-6.9-1.3 | CGML-6.9-1 | X | a second `CGML_META` comment; a comment link attached to `CGML_META` (2 variants) → rejected |
| T-7.1-1.1 | CGML-7.1-1 | A | `F-MIN` (none), `F-GEO-S` (short), `F-GEO-F` (full) → mode detected correctly |
| T-7.2-1.2 | CGML-7.2-1-5 | X | edge `dGeometry` present in a `short`-mode document → rejected or reported |
| T-7.2-1.3 | CGML-7.2-1-* | X | wrong geometry object kind: point on a state; rect on an initial (2 variants) → rejected or reported |
| T-8.4-2.1 | CGML-8.4-2 | X | `dCollapsed` state without a region subgraph → rejected |
| T-8.5-2.2 | CGML-8.5-2 | X | comment link targeting another comment link → rejected |
| T-8.5-3.1 | CGML-8.5-3 | X | plain transition (no `dPivot`) targeting an edge id → rejected |
| T-8.5-1.2 | CGML-6.7-2 | X | comment link to a transition of the other state machine (`X-8.5-1-other-machine-transition`) → rejected |
| T-8.5-4.1 | CGML-8.5-4 | X | `dPivot` = `dName` on a link to a transition (`X-8.5-4-name-on-transition`) → rejected |
| T-9.1-2.2 | CGML-9.1-2 | X | `geometry/ full` link without `dSourcePoint`; whole-element link without `dTargetPoint` → reported |
| T-10.1-3.1 | CGML-10.1-3 | X | duplicate SM formal names; duplicate sibling-state formal names (2 variants) → rejected |
| T-FA-5-2.1 | CGML-FA-5-2 | X | two state machines in an FA document (`X-FA-5-2-two-machines`) → rejected |
| T-FA-3-1.1 | CGML-FA-3-1 | X | a `choice` pseudostate (`X-FA-3-1-choice`); a collapsed composite state (`X-FA-3-1-collapsed`) → rejected |
| T-FA-3.1.1-1.1 | CGML-FA-3.1.1-1 | A | a composite state with one region (`F-FA-NESTED`) → accepted |
| T-FA-3.1.1-1.2 | CGML-FA-3.1.1-1 | X | a composite state with two regions (`X-FA-3.1.1-1-two-regions`) → rejected |
| T-FA-3.1.1-2.1 | CGML-FA-3.1.1-2 | X | a transition into a composite state without an initial (`X-FA-3.1.1-2-composite-no-initial`) → rejected |
| T-FA-3.1.1-3.1 | CGML-FA-3.1.1-3 | A | a child transition shadowing the parent's by the same symbol (`F-FA-NESTED`) → accepted |
| T-FA-3.1.1-3.2 | CGML-FA-3.1.1-3 | X | two transitions from one state by the same symbol (`X-FA-3.1.1-3-two-transitions-same-symbol`) → rejected |
| T-FA-3.2-1.1 | CGML-FA-3.2-1 | X | no initial at the top level (`X-FA-3.2-1-no-initial`) → rejected |
| T-FA-3.3-1.1 | CGML-FA-3.3-1 | X | a final state inside a composite state (`X-FA-3.3-1-nested-final`) → rejected |
| T-FA-3.3-2.1 | CGML-FA-3.3-2 | X | `EOF` into a plain state (`X-FA-3.3-2-eof-to-state`); a symbol transition into the final state (`X-FA-3.3-2-symbol-to-final`) → rejected |
| T-FA-4-1.1 | CGML-FA-4-1 | X | `FA_INPUT` and `FA_INPUT_RE` in one document (`X-FA-4-1-two-input-alphabets`) → rejected |
| T-FA-4-3.1 | CGML-FA-4-3 | A | every symbol in its declared alphabet (`F-FA-ALPHABET`) → accepted |
| T-FA-4-3.2 | CGML-FA-4-3 | X | a transition symbol outside the declared `FA_INPUT` (`X-FA-4-3-symbol-not-in-alphabet`) → rejected |
| T-ARCH-3.2-1.1 | CGML-ARCH-3.2-1 | X | two top-level graphs (`X-ARCH-3.2-1-two-graphs`) → rejected |
| T-ARCH-3.2-3.1 | CGML-ARCH-3.2-3 | W | written documents place the edges after the nodes of the root, as `F-ARCH-LINKS` does → informational (SHOULD) |
| T-ARCH-3.3-1.1 | CGML-ARCH-3.3-1 | X | no `CGML_META` (`X-ARCH-3.3-1-no-meta`); `CGML_META` without `platform` beside a `run/` (`X-ARCH-3.3-1-no-platform`) → rejected |
| T-ARCH-3.3-1.2 | CGML-ARCH-3.3-1 | A | no `platform` and no `run/` (`F-ARCH-SYSTEMS`) → accepted |
| T-ARCH-4.1-1.2 | CGML-ARCH-4.1-1 | X | two elements named `R1`, one of them in a level (`X-ARCH-4.1-1-duplicate`) → rejected |
| T-ARCH-5.1-1.1 | CGML-ARCH-5.1-1 | X | a port in the root (`X-ARCH-5.1-1-port-in-root`); a port without `dName` (`X-ARCH-5.1-1-port-no-name`); a junction in the nested graph of an element (`X-ARCH-5.1-1-junction-in-element`) → rejected |
| T-ARCH-5.1-2.1 | CGML-ARCH-5.1-2 | X | two ports `1` of one element (`X-ARCH-5.1-2-duplicate-port`) → rejected |
| T-ARCH-5.1-3.1 | CGML-ARCH-5.1-3 | W | a written port point lies on the border of its element, as the ports of `F-ARCH-LINKS` do → informational (SHOULD) |
| T-ARCH-6-1.1 | CGML-ARCH-6-1 | X | a connection to an element (`X-ARCH-6-1-to-element`); to a level (`X-ARCH-6-1-to-level`) → rejected |
| T-ARCH-6-1.2 | CGML-ARCH-6-1 | A | port to port, port to junction, junction to junction (`F-ARCH-MIN`, `F-ARCH-LEVELS`) → accepted |
| T-ARCH-9-1.1 | CGML-ARCH-9-1 | X | a level inside a level (`X-ARCH-9-1-nested-level`) → rejected |
| T-ARCH-9-1.2 | CGML-ARCH-9-1 | A | two levels, an element outside them (`F-ARCH-LEVELS`) → accepted |
| T-ARCH-9-4.1 | CGML-ARCH-9-4 | X | `level/` in `CGML_META` beside a level node (`X-ARCH-9-4-mark-and-level`); `time/ fast` in `CGML_META` (`X-ARCH-9-4-time`) → rejected |
| T-ARCH-9-4.2 | CGML-ARCH-9-4 | A | `level/` and `time/` in `CGML_META`, no level nodes (`F-ARCH-INSTRUMENT`) → accepted |
| T-ARCH-11-1.1 | CGML-ARCH-11-1 | A | comment links to an element, a port, a junction, a connection and a level (`F-ARCH-LINKS`) → accepted |

### 3.5 Integration tests (implementations under test)

Positive parsing, writing, and round-trip behavior over the full fixtures; runs only on documents
that pass L1–L4.

| Test | Req | Type | Fixture / action → expectation |
|---|---|---|---|
| T-5.5-2.1i | CGML-5.5-2 | A | declared/undeclared key-block twins parse to identical models |
| T-5.10-1.1 | CGML-5.10-1 | A | `gFormat` before the keys and a key id declared per element kind → parsed (the two GraphML deviations tolerated) |
| T-5.6-2.1 | CGML-5.6-2 | A | `F-MULTI` → two SMs in model |
| T-6.1-3.1 | CGML-6.1-3 | A | SM `dGeometry` rect in `F-GEO-S` → parsed |
| T-6.1-5.1 | CGML-6.1-5 | A | `F-MULTI` names/content of both SMs correct |
| T-6.1-5.2 | CGML-6.1-5 | A | `F-EMPTY-SM` — SM with zero elements → accepted |
| T-6.1-5.3 | CGML-6.1-5 | RT | `F-EMPTY-SM` round-trip → still valid, meta preserved |
| T-6.2-1.1 | CGML-6.2-1 | A | plain node → simple state in model |
| T-6.2-2.1 | CGML-6.2-2 | A | state without `dName`; two unnamed siblings → both accepted as unnamed |
| T-6.2-4.1 | CGML-6.2-4 | A | state `dData` with entry/exit blocks → parsed per 6.8 |
| T-6.2-5.1 | CGML-6.2-5 | A | state rect geometry → parsed |
| T-6.3-1.1 | CGML-6.3-1 | A | edge without `dData` → triggerless transition |
| T-6.3-3.1 | CGML-6.3-3 | A | self-loop edge → accepted |
| T-6.4-2.1 | CGML-6.4-2 | A | one fixture per core value `initial`/`final`/`choice`/`terminate` → correct vertex kind |
| T-6.4-2.3 | CGML-6.4-2 | A | `dVertex` = `fork` → tolerated on read as unknown vertex |
| T-6.4-2.4 | CGML-6.4-2 | W | no written document ever contains `fork`/`join` |
| T-6.4-3.1 | CGML-6.4-3 | A | named pseudostate; point geometry on initial/final; rect on choice → parsed |
| T-6.5-3.1 | CGML-6.5-3 | I | written region ids use `parent:` convention → informational |
| T-6.5-4.1 | CGML-6.5-4 | A | single region subgraph without `dRegion` → parsed as the region |
| T-6.5-6.1 | CGML-6.5-6 | A | region `dName` → region title in model |
| T-6.5-7.1 | CGML-6.5-7 | A | region without `dGeometry` in a short document → geometry of the parent state assumed |
| T-6.5-8.2 | CGML-6.5-8 | A | child-state transitions at top level → correctly resolved to nested endpoints |
| T-6.6-1.1 | CGML-6.6-1 | A | informal and formal comments (`F-CMT`) → correct kinds |
| T-6.6-2.1 | CGML-6.6-2 | A | comment with body, title, rect geometry → parsed |
| T-6.6-3.1 | CGML-6.6-3 | I | formal comment body byte-identical after round-trip → informational (SHOULD) |
| T-6.6-4.1 | CGML-6.6-4 | I | comment without links → belongs to its state machine (6.6.2) |
| T-6.8-4.4 | CGML-6.8-4-3 | I | one event per transition — the format's limitation of ПНСТ 984-2024 7.6.7.2 |
| T-6.8-4.5 | CGML-6.8-4-4 | I | event names global to the document |
| T-6.9-6.1 | CGML-6.9-6 | I | metadata parameters apply to every state machine of the document |
| T-6.7-1.1 | CGML-6.7-1 | A | comment link with `dPivot` = `dName` / `dData` → parsed as link, not transition |
| T-6.7-3.1 | CGML-6.7-3 | A | link with `dChunk` substring → parsed |
| T-6.7-2.3 | CGML-6.7-2 | A | `F-LINKS`: links to a pseudostate, a composite state, another comment, across a region boundary → parsed and preserved |
| T-6.7-5.1 | CGML-6.7-5 | A | `F-LINKS`: the same subject linked twice from one comment, several links per comment → all preserved |
| T-6.8-2.2 | CGML-6.8-2 | RT | multi-block `dData` with multi-line behaviors → block structure preserved |
| T-6.9-1.2 | CGML-6.9-1 | A | meta on an otherwise empty SM (`F-EMPTY-SM`) → all parameters readable |
| T-7.2-1.1 | CGML-7.2-1-1…4,6 | A | `F-GEO-S`: rect on SM/state/choice/comment/region; point on initial/final; label point and rect → all parsed with correct object kinds |
| T-7.2-2.2 | CGML-7.2-2 | RT | coordinates preserved through round-trip within the §2.1 tolerance |
| T-7.2-3.1 | CGML-7.2-3 | A | zero-size rects in a short document (appendix Г.2) → sizes reconstructed on load |
| T-7.2-4.1 | CGML-7.2-4 | A | element without `dGeometry` in short doc → flagged non-visualized; children of a geometry-less composite → hidden |
| T-8.1-1.1 | CGML-8.1-1 | A | submachine node with `file://` reference → parsed, reference preserved |
| T-8.1-1.2 | CGML-8.1-1 | A | internal SM reference → resolved within document |
| T-8.1-1.3 | CGML-8.1-1 | I | unresolvable external reference → tolerated on parse, reported |
| T-8.1-2.2 | CGML-8.1-2 | A | submachine node with a valid no-keys entry/exit subgraph → accepted, points nested under it |
| T-8.2-1.1 | CGML-8.2-1 | A | `shallowHistory` and `deepHistory` vertexes → correct kinds |
| T-8.2-2.1 | CGML-8.2-2 | A | history inside a region and at SM level → accepted |
| T-8.3-1.1 | CGML-8.3-1 | A | `entryPoint`/`exitPoint` vertexes → correct kinds |
| T-8.3-2.1 | CGML-8.3-2 | A | entry/exit points inside a state, at SM level, adjacent to a submachine state → accepted |
| T-8.3-3.1 | CGML-8.3-3 | A/RT | `F-EXT-SUB-GEO`: named entry/exit points of a submachine state carrying point geometry on the parent border (appendix В) → parsed; the point geometry survives round-trip within the §2.1 tolerance |
| T-8.4-1.1 | CGML-8.4-1 | A/RT | `dCollapsed` composite with region → parsed; flag survives round-trip |
| T-8.5-1.1 | CGML-8.5-1 | A | comment link (`dPivot` present) targeting an edge id → parsed as link-to-transition |
| T-8.5-4.2 | CGML-8.5-4 | A | `F-EXT-LINK-GEO`: `dData` chunks naming the event, the guard and the action of the transition label → parsed |
| T-9.1-1.1 | CGML-9.1-1 | A | `F-GEO-F`: edge polyline points, `dSourcePoint`, `dTargetPoint`, label rect → parsed |
| T-9.1-1-1.1 | CGML-9.1-1-1 | A | polyline with one intermediate point, relative to the source's top-left → coordinates in model |
| T-9.1-1-1.2 | CGML-9.1-1-1 | A | `F-EXT-LINK-GEO`: a comment link with a polyline → the point preserved in the canonical dump |
| T-9.1-1-2.1 | CGML-9.1-1-2 | A | `dSourcePoint` on every full-mode edge → parsed relative to the source |
| T-9.1-1-3.1 | CGML-9.1-1-3-1…3 | A | `F-EXT-LINK-GEO`: `dTargetPoint` on a transition, a link to a node, a link to a transition → parsed and preserved in the canonical dump (the frame interpretation is a rendering semantic covered by the implementations' own geometry tests, not by the fixtures) |
| T-9.1-1-4.1 | CGML-9.1-1-4 | A | label geometry as a rect → parsed |
| T-9.1-1-5.1 | CGML-9.1-1-5 | X | label rect with zero `width` in a full document → rejected or reported |
| T-9.1-2.1 | CGML-9.1-2 | W | full-mode writer output contains complete geometry (L1–L4 check) |
| T-9.3-3.1 | CGML-9.3-3 | A | `markupLanguage` metadata default applied to comments without own `dMarkup` |
| T-10.1-1.1 | CGML-10.1-1 | A | `dFormalName` on a node and on an SM graph → parsed |
| T-10.2-1.1 | CGML-10.2-1 | RT | formal comment body (init data) preserved verbatim |
| T-10.3-1.1 | CGML-10.3-1 | A | `CGML_COMPONENT LED1` comment with `type/ LED` and `name/` params → parsed to component description |
| T-10.3-2.1 | CGML-10.3-2 | I | every SM using a component defines it → informational (platform semantics) |
| T-FA-4-4.1 | CGML-FA-4-4 | RT | alphabet comments without geometry round-trip with their bodies verbatim (`F-FA-ALPHABET`) |
| T-FA-2.4-1.1 | CGML-FA-2.4-1 | I | execution semantics of an FA document → informational (executor behaviour) |
| T-ARCH-3.1-1.2 | CGML-ARCH-3.1-1 | RT | `F-ARCH-*` round-trip → the `gFormat` value kept, the canonical dump equal |
| T-ARCH-3.1-2.1 | CGML-ARCH-3.1-2 | X | `F-ARCH-MIN` read without the architecture option → rejected, the message naming an architecture (each library's own tests: the harness drivers read with the option) |
| T-ARCH-3.1-2.2 | CGML-ARCH-3.1-2 | X | `F-ARCH-MIN` written in the yEd or the Lapki dialect → refused |
| T-ARCH-4.1-4.1 | CGML-ARCH-4.1-4 | RT | the element bodies of `F-ARCH-LINKS`, `colour/ red` included, round-trip in order and verbatim |
| T-ARCH-6-3.1 | CGML-ARCH-6-3 | A | the polyline, the source and target points and the label point of the data link of `F-ARCH-LINKS` → parsed and preserved in the canonical dump |
| T-ARCH-9-3.1 | CGML-ARCH-9-3 | RT | `F-ARCH-LEVELS` round-trip → the level order kept |
| T-ARCH-10-1.1 | CGML-ARCH-10-1 | RT | `architecture/ robot.graphml` of `F-ARCH-LINKS`, the references of `F-ARCH-SYSTEMS` kept as written |

Plus the cross-cutting suites of §2.2 (`RT-ALL`, `VAL-OUT`, `TOL-EXT`, `GEO-AGNOSTIC`, `FIELD`).

## 4. Coverage summary

- Requirements in the testing spec: **199** (all covered; sub-groups covered via their parent or item tests; 20 of them EXT-FA, 27 EXT-ARCH with their fixtures and rules pending).
- Test rows: **283**, ≈ 315 concrete cases counting multi-variant rows (33 rows EXT-ARCH).
- By layer: L1 = 10, L2 = 33, L3 = 101, L4 = 65, INT = 73 rows (+5 cross-cutting suites).
- Every MUST with an [X] sense has at least one rejection test at exactly one layer; the
  `fixtures/negative` corpus carries one document per rejection rule of `cgmlval`.
- Requirements checked at two layers get split ids (`T-6.1-1.2a` structure / `T-6.1-1.2b` value).

## 5. Open items for the implementation phase

- The L2 schema is the RELAX NG pair in `schema/` (XSD 1.0 cannot express key-dependent
  content); its base profile is kept equal to the ERROR-level rules of `cgmlval`.
- Exact canonical textual dump format behind the golden files.
- Per-implementation capability declarations: which profiles each implementation claims.
- Policy for "rejected **or reported**" rows: strict mode vs warning mode, decided per implementation.
- Whether `T-5.1-1.2` (non-UTF-8) and other tolerance cases should be profile-dependent.
- Coordinate tolerance value (§2.1) — confirm 0.01 against the implementations' float formatting.
