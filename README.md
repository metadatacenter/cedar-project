# CEDAR Project

[![CI](https://github.com/metadatacenter/cedar-project/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/metadatacenter/cedar-project/actions/workflows/ci.yml)

This repository contains a Maven POM for building all CEDAR Java-based components. The repository can also be used to report CEDAR issues.
To access the CEDAR application, visit [CEDAR Workspace](https://workspace.metadatacenter.org).
You will be prompted to log in, and can create an account if you do not have one.

For general information about CEDAR see [our project web site](https://metadatacenter.org/), and for user, developer, and installation documentation see [CEDAR Documentation](https://metadatacenter.readthedocs.io/en/latest/).

Developer-focused documentation is in the
[CEDAR backend runbook](https://github.com/metadatacenter/cedar-development/blob/develop/ops/BACKEND-RUNBOOK.md),
which covers the architecture, bringing the stack up, building, and testing.

Before [building CEDAR](https://metadatacenter.readthedocs.io/en/latest/install-developer/building-the-code/),
note that Maven requires Java 21 and must first be executed on the POM in the
[CEDAR parent repository](https://github.com/metadatacenter/cedar-parent)
to generate appropriate configuration information and version dependencies for the build. From a
configured CEDAR workspace, `cedarcli build java` runs the full Java build in dependency order.

Notes for CEDAR releases can be found in the Release section of this repo.

## Questions

If you have questions about this repository, please subscribe to the
[CEDAR Developer Support mailing list](https://mailman.stanford.edu/mailman/listinfo/cedar-developers).
After subscribing, send messages to cedar-developers at lists.stanford.edu.

