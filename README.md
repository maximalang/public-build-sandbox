# Public build sandbox

Temporary, manually dispatched reproducible builds of explicitly permitted open-source software. No private project files, credentials, device configuration or secrets are committed or provided to workflows. Standard GitHub-hosted free runners only. Candidate artifacts are retained for one day; no automatic releases or deployments.

The BlueZ workflow rebuilds verified official Canonical security source using Ubuntu 24.04 amd64 dependencies. Generated packages are local rebuilds, not an Ubuntu-supported Noble release. Installation requires separate hardware testing, dependency/rollback verification and authorization.
