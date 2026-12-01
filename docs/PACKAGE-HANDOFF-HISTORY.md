# Earlier package handoff

<a id="adopt-the-reviewed-package-source"></a>

## Review the earlier 0.4.0 package handoff

[The accepted `0.4.0` binding](https://github.com/driftframestudios/lims-eln-program-specification/blob/a307f422596e5098ac5efca29968212b5e24da0b/release/contract-package-coordinate.json)
owns the reviewed commit, scoped digest, transport, authentication posture,
and consumer-conformance checks for the installation below.
[The current package coordinate](../release/contract-package-coordinate.json)
tracks the successor's own version and review standing. Adopt that successor
through its exact reviewed source and the receiving repository's checks.
The retained reviewed `0.4.0` source coordinate is:

```text
d8f41d0ce98a75120c99f0a23d00796ae8a8b913
```

An authenticated PEP 508 installation uses that full commit:

```sh
python3 -m pip install \
  "lims-eln-program-specification @ git+https://github.com/driftframestudios/lims-eln-program-specification.git@d8f41d0ce98a75120c99f0a23d00796ae8a8b913"
```

HTTPS is the canonical private-distribution transport. Git obtains credentials
from a configured credential helper or short-lived GitHub App token; committed
requirement text stays free of credentials. A team that already manages deploy
keys and host verification can use SSH to resolve the same full commit.

For active work in this repository:

```sh
python3 -m pip install -e .
```

For a sibling checkout during local development:

```sh
python3 -m pip install -e ../lims-eln-program-specification
```

The editable route is convenient for development. Release conformance uses a
reviewed immutable commit and the scoped package digest.

<a id="verify-a-receiving-installation"></a>

## Verify the earlier 0.4.0 installation

A receiving repository checks the installed distribution's PEP 610
`direct_url.json` and confirms:

- `vcs_info.commit_id` equals the reviewed full commit;
- distribution and import versions are `0.4.0` for that reviewed source;
- the package reports contract version `1.0.0`;
- the scoped package-source digest matches the reviewed binding;
- the operation catalog and Golden Specimen scenario load;
- both shaped example observations load;
- the canonical administrative bundle and its examples load; and
- every schema named by `SCHEMA_RESOURCE_NAMES` loads as a JSON object.

The reviewed coordinate may move to a later commit at the same package version
only when its scoped package digest is identical. A package-content change
advances both version and digest, and each consumer adopts either replacement
through review.

[Return to the package guide](../src/lims_eln_contracts/README.md).
