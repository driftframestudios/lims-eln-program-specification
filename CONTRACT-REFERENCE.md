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
