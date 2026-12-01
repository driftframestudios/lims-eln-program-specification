# Shared Program contract reference

## Shared Python contract nucleus

[`src/lims_eln_contracts`](src/lims_eln_contracts) publishes the small runtime
contract shared by implementation, simulation, and comparison work. It gives
each repository the same vocabulary for:

- evidence mode and assurance stage;
- strict specimen commands;
- bounded operations, requests, effect summaries, and receipts;
- comparative observation envelopes; and
- the executable golden-specimen journey.

The package owns wire meaning and canonical digests. Each consuming service
continues to own authenticated identity, authorization, domain behavior,
persistence, and accountable decisions. This keeps agency calibrated to the
role that can exercise it.

The released resources travel inside the package:

- [`operations.v1.json`](src/lims_eln_contracts/resources/operations.v1.json)
  carries the three versioned operation definitions;
- [`golden-specimen.v1.json`](src/lims_eln_contracts/resources/scenarios/golden-specimen.v1.json)
  carries one synthetic, executable specimen journey; and
- [`resources/schemas`](src/lims_eln_contracts/resources/schemas) carries the
  generated JSON Schema projections for non-Python consumers.

### Shared Golden Specimen result

The Golden Specimen observation places its common comparison fields in
`result.projection` and keeps producer-specific detail in
`result.producer_detail`. The surrounding observation continues to state its
evidence mode, assurance stage, source, provenance, approvals, and data class.
Implementation and simulation can therefore report the same decision-relevant
result while retaining the detail each repository owns.

The surrounding observation binds that result to the released source scenario
with its identifier, semantic version, and canonical scenario digest. A
comparator verifies this three-part coordinate before it compares projection
bytes, so a revised command, instrument message, expected state, or recovery
route receives a new source identity even when its scenario identifier remains
familiar.

The projection carries the tenant and specimen identities, released lifecycle
revision, current custody location, scientific measurement, accepted review
resolution, and approval receipt with the release timestamp. Its stable
identity is `urn:driftframe:lims-eln:golden-specimen-result`, its current
version is `1.0.0`, and its comparison rule is `exact-version`. A comparator
verifies all three values before comparing canonical projection bytes. A later
projection version can receive an explicit adapter when its meaning is settled.

The package includes an
[`implementation`-shaped example](src/lims_eln_contracts/resources/observations/golden-specimen.implementation.v1.json)
and a
[`simulation`-shaped example](src/lims_eln_contracts/resources/observations/golden-specimen.simulation.v1.json).
Their shared projection has canonical digest
`sha256:cead042eaf3ca8f72b9c30c41d9acb0bd9255027448f3b28e3451305bed1aef1`.
These resources establish the exchange shape. Producer execution and governed
evidence establish the environment-specific result and its assurance stage.
Each example binds its local configuration and complete result to the SHA-256
digests carried in the observation.
The generated
[`golden-specimen-result-projection.v1.schema.json`](src/lims_eln_contracts/resources/schemas/golden-specimen-result-projection.v1.schema.json)
provides the closed structural boundary and declares the temporal invariant for
non-Python consumers. The typed loader enforces that review resolves at or
before release; another consumer applies the same declared invariant alongside
JSON Schema validation.

### External benchmark and administrative context

The versioned
[`external-administrative-contracts.v1.json`](src/lims_eln_contracts/resources/external-administrative-contracts.v1.json)
canonical conformance bundle leads to the source-neutral administrative
adapter, administrative context,
raw-preserving insurance classification, coverage enrollment, declared policy,
reviewed decision, impact observation, population scenario, and provenance
contracts. It also records compatibility, invalidation, ownership, examples,
and the event that permits receiving repositories to adopt this family. The
three files under `resources/administrative/` are deterministic, byte-checked
reader projections of this one authored bundle.

The generated
[`administrative-adapter-contract.v1.schema.json`](src/lims_eln_contracts/resources/schemas/administrative-adapter-contract.v1.schema.json)
supports adapter design and replay behavior as a stand-alone boundary. The generated
[`external-administrative-contract-set.v1.schema.json`](src/lims_eln_contracts/resources/schemas/external-administrative-contract-set.v1.schema.json)
provides the dependency-closed family. Open domain vocabularies retain system,
version, code, and display identity; closed workflow states remain explicit.
The [`schema index`](schemas/README.md) places both roots beside the Program's
release and promotion schemas and names each behavior authority.

The repository-owned
[`insurance and administrative adapter`](src/lims_eln_contracts/resources/administrative/insurance-administrative-adapter.v1.json)
example describes representative raw records, six connected ETL stages, and a
convergent replay requirement. It is a design contract rather than an executed
adapter; its local synthetic inputs illustrate mechanics without binding this
family to a particular repository, release, dataset, or runtime. The
independently authored
[`multi-label policy example`](src/lims_eln_contracts/resources/administrative/independent-multilabel-policy.v1.json)
exercises accepted single- and multi-label classifications, unknown and
abstained states, pending enrollment, missing input, precedence-resolved rule
conflict, deterministic evaluation, and a reviewed revision. The
[`administrative counterfactual`](src/lims_eln_contracts/resources/administrative/administrative-counterfactual.v1.json)
keeps clinical evidence and output unchanged while administrative state and
output vary.

[`docs/EXTERNAL_ADMINISTRATIVE_CONTRACTS.md`](docs/EXTERNAL_ADMINISTRATIVE_CONTRACTS.md)
explains ownership, compatibility, invalidation, adoption, and evidence
ceilings. These fixtures establish contract behavior. Population calibration,
live-payer semantics, clinical validity, configured deployment, and accountable
operational acceptance continue through their named evidence routes.

#### Artifact classes and dataset metadata

The Program distributes several machine-readable artifact classes rather than
one undifferentiated dataset. Their current documentation route follows the
meaning they own:

| Artifact class | Examples | Standing and default documentation |
| --- | --- | --- |
| Canonical state | contracts, release coordinates, accepted scenario definitions | Versioned source owns meaning; schema, migration note, and release receipt explain use |
| Synthetic fixtures | administrative examples and Golden Specimen inputs | Independently authored test or demonstration input with its construction and claim ceiling beside it |
| Validation corpora | language-policy and migration cases | Named oracle scope, case inventory, generation or review method, and manifest digest |
| Evidence registries and receipts | open-receipt ledgers, observations, and promotion records | Attributable claims about a named source and environment; they are not training labels or operational ground truth |
| Generated manifests and projections | schemas, reader projections, Pages and release inventories | Derived bytes with one canonical owner, generator, parity check, and replacement event |

This compact classification is the default across the constellation. A JSON
collection earns a package-local dataset card when it becomes an independently
distributed, versioned collection intended for analysis, training,
benchmarking, or reuse outside its owning check. The card then records
motivation, composition, generation or collection, preprocessing and review,
intended and unsuitable uses, population and privacy limits, distribution,
versioning, and maintenance. The Simulation scenario packs are the strongest
near-term candidate when
[Simulation #38](https://github.com/driftframestudios/lims-eln-simulated-final-state/issues/38)
turns them into a shared collection; a solitary executable fixture remains
adequately served by its local README and contract.

[MLCommons Croissant 1.1](https://mlcommons.org/croissant/1.1) becomes useful
only when that collection has stable distributions and record structure worth
machine discovery or loading. At that point its JSON-LD can identify dataset,
`FileObject` or `FileSet`, `RecordSet`, fields, checksums, provenance, and use
conditions. Croissant complements the human-readable dataset card and the
repository's canonical manifests; it does not replace either. The current
Program contracts, Enterprise test fixtures, Comparative receipts, Governance
examples, and Gist Registry teaching fixtures remain below that promotion
threshold. Comparative can reconsider the same route if a versioned
multi-observation calibration or benchmark corpus becomes an independently
published input through
[Comparative #41](https://github.com/driftframestudios/lims-eln-comparative-evidence/issues/41).

#### Typed admission

Pydantic strengthens these external boundaries through strict types, declared
fields, finite numbers, and immutable model instances. The JSON parser also
rejects duplicate keys and non-finite numeric tokens; callers can proceed by
supplying one value per key and a finite measurement or explicit textual state.

### Install the shared contract package

The package-level [`README`](src/lims_eln_contracts/README.md) owns installation,
reviewed source coordinates, PEP 610 conformance, editable development,
resource-loading examples, replacement rules, and generated-schema checks.
[`release/contract-package-coordinate.json`](release/contract-package-coordinate.json)
remains the machine-readable authority for the reviewed package source and its
scoped digest.

[Return to the Program README](README.md).

## Bounded callers

[`specifications/bounded-caller.json`](specifications/bounded-caller.json)
defines one service-owned contract for humans, workloads, workflows, and
task-scoped AI callers. The service derives identity from authenticated
context, validates strict inputs, enforces tenant and resource scope, applies
budgets, rechecks effect preconditions, and emits an attributable receipt.

The specification-by-example suite covers:

- one authorized read;
- one narrow idempotent metadata correction;
- one approval-gated migration cutover.

An AI caller selects released operations through an allowlist. It gains no
independent Scientific, Quality, Regulatory, Security, Operations, or business
authority. Consequential approvals bind operation version, canonical request
digest, tenant, effect ceiling, intended use, expiry, and recovery coordinates.
The outer request and released payload carry one approval receipt identity,
keeping the reviewed payload and execution grant joined at the service boundary.

## Database modernization contracts

[`database/primitive-findings.json`](database/primitive-findings.json) records
critical or high cross-repository findings with stable identities,
source locations, material effects, affirmative target states, and correction
bindings. [`plans/database-modernization-plans.json`](plans/database-modernization-plans.json)
compares routes against a declared probability event and synthesizes a
chain with a recalibration interstitial after every stage. The
reference and implementation probability tables are bounded local derivatives;
the canonical program estimates remain the cross-route comparison surface.

[`database/constellation-finding-index.json`](database/constellation-finding-index.json)
binds the overlapping program, reference, and implementation
finding records to immutable source commits, raw ledger digests, record identities,
counts, and each exact probability event's relationship to the canonical event.

[`specifications/data-primitives.json`](specifications/data-primitives.json)
defines canonical temporal, identifier, digest, measurement, unit, vocabulary,
JSON, nullability, tenancy, event, idempotency, evidence, and access-path
semantics. [`specifications/database-migration.json`](specifications/database-migration.json)
defines a tool-neutral PostgreSQL schema-migration capability contract, the
selected Flyway Community 13.0.0 profile, ownership boundaries,
reconciliation dimensions, release gates, and a retained-test
verification matrix. Flyway owns ordering, checksummed history, coordination,
and status. Program SQL owns PostgreSQL domain semantics; vendor-supported
lifecycle paths, cross-vendor reconciliation, and accountable release evidence
retain their separate owners.

[`receipts/database-open-receipts.json`](receipts/database-open-receipts.json)
preserves future-observed proof obligations. The digest-bound
[`release/database-release-manifest.json`](release/database-release-manifest.json)
joins those obligations to the contract artifacts and specification-by-example
suite. Implementation 0.3.2 is pinned; migration-head, catalog, executable,
configured-environment, and accountable-acceptance observations remain open. See
[`docs/DATABASE_MODERNIZATION.md`](docs/DATABASE_MODERNIZATION.md) for the
probability posture, evidence boundaries, synthesized chain, and interstitials.
The [`database constellation ledger`](docs/DATABASE_CONSTELLATION_LEDGER.md)
interprets that machine index and connects it to the governance, reference,
implementation, simulation, and comparison proof surfaces.

## Evidence ladder

`specified → simulated → locally_verified → configured_environment_qualified
→ representative_rehearsal_completed → intended_use_validated
→ accountably_accepted`

Each stage states its own evidence mode. A simulated future reality may
exercise and close the full shape of any stage with synthetic environments,
measurements, and role-bound decisions. That result remains
`evidence_mode: simulated`. The program design carries
`authority: advisory_design_only`; an executed canonical closure can be
definitive inside its named selected future reality while retaining
`production_authorization_effect: none`. Its separately tracked observed
successor begins open and can advance later through environment-bound evidence
and accountable human decisions.

<a id="simulated-closure-of-the-four-substantive-receipt-classes"></a>

## Simulated closure of receipt classes

[`simulations/future-reality-closure-v0.3.json`](simulations/future-reality-closure-v0.3.json)
is the advisory program design for a coherent 2028 future and fully specifies:

- configured Sapio, Benchling, and LabKey environments;
- representative migration, rollback, clean restore, continuity, and data exit;
- production-bound security, privacy, AWS configuration and secret lifecycle,
  observability, support, and incident operation;
- distinct Scientific, Quality, and Regulatory acceptance.

The underlying receipt records point to their class-level
closures. Every record preserves both `closed_in_future_reality` for the
simulated branch and `open` for its future observed branch.

[`simulations/simulated-receipt-closure.v2.json`](simulations/simulated-receipt-closure.v2.json)
is the exact canonical closure emitted by the executable simulation inside the
historical 2.0.1 bundle family and validated by the Program's accepted
Governance 2.1.0 projection.
Its identity is `FUTURE-REALITY-LIMS-2028-001`, and its canonical
JSON digest is
`sha256:33bcc14da24309b7716728b3f0204008e8f7ebf58de75f9e40a5986b421f06b5`.
It contains the receipt families, declares `closed_in_simulation`,
preserves the environment-observed branch as `separate_unasserted_state`, and
grants zero production-authorization effect. The advisory design uses the
distinct identity `FUTURE-REALITY-DESIGN-LIMS-2028-001`; one identity therefore
denotes one modeled reality and authority posture.

[`simulations/future-reality-2028-06-30-v1.json`](simulations/future-reality-2028-06-30-v1.json)
is the byte-identical canonical bundle shared with the simulation and
comparison surfaces. It binds reference result digest
`sha256:5ed067887dc02d2a4c85845d3d25ab6b3fbee857011bed7e5b528e4e58c03861`
and aggregate artifact digest
`sha256:ddbce2fe891bfcd70515005714cdabf34e6430869cc2e2a4daca59016ac6ce3b`.

[`specifications/receipt-vocabulary-map.v1.json`](specifications/receipt-vocabulary-map.v1.json)
version-controls the mapping from individual governance receipt families to
program proof classes and grouped canonical closure families. It also makes
the `closed_in_future_reality` → `closed_in_simulation` and observed
`open` → `separate_unasserted_state` transitions explicit.
