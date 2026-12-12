..
   SPDX-FileCopyrightText: © 2020 Open Networking Foundation <support@opennetworking.org>
   SPDX-License-Identifier: Apache-2.0

Release Process
===============

SD-Core releases are driven by the **VERSION** file in each repository and by GitHub Actions
workflows. Tags, container images and Helm charts are produced only by CI, never by hand.

Versioning
----------

* Every component repository (for example ``amf``, ``smf`` or ``upf``) and the
  ``sdcore-helm-charts`` repository has a **VERSION** file holding a SemVer version.

* Between releases, **VERSION** carries a ``-dev`` suffix (for example ``3.3.5-dev``).

* A release is made by merging a pull request to ``main`` that drops the suffix (for example
  ``3.3.5-dev`` to ``3.3.5``).

* A released version can't be re-released or "fixed". If a release has a problem, make a new
  version with the fix.

Release pipeline
----------------

When a change to **VERSION** is merged to ``main``, the repository's ``push.yml`` workflow
runs these jobs:

* ``tag-github``: tags the commit ``vX.Y.Z`` (for example ``v3.3.4``) when **VERSION** holds
  a released version. Tags are unique: no two commits get the same release tag.

* ``release-image``: builds the container image and publishes it, tagged with the released
  version, to the ``omec-project`` packages on GitHub
  (https://github.com/orgs/omec-project/packages).

* ``update-version``: opens a pull request that moves **VERSION** to the next patch
  ``-dev`` version (for example ``3.3.4`` to ``3.3.5-dev``), so development continues
  without a manual step.

* ``sbom-source`` and ``grype-scan``: generate an SPDX software bill of materials for the
  release and scan it for known vulnerabilities.

The jobs are reusable workflows from the ``omec-project/.github`` repository.

Helm charts
-----------

* All charts in ``sdcore-helm-charts`` share the repository's single **VERSION**. Chart
  versions are not bumped chart by chart.

* On every merge to ``main``, CI sets each chart's version from **VERSION** and publishes the
  charts to ``oci://ghcr.io/omec-project``:

  * a released version ``X.Y.Z`` is published as is;
  * a ``X.Y.Z-dev`` version is published as the pre-release ``X.Y.Z-dev.<run number>``.

* A chart release should reference only released, SemVer-tagged container images.

* The charts repository is tagged and gets its next ``-dev`` version the same way as the
  component repositories.

Release branches
----------------

Development happens on ``main``. Fixes for earlier releases go on release branches named
``rel-X.Y`` in the component repositories (for example ``rel-2.2``). The branch name follows
the SD-Core release, not the component's own version.

To release a fix for an earlier release:

1. Merge the fix to ``main`` first, when it applies there too.

2. Cherry-pick it to the matching ``rel-X.Y`` branch, raise the patch version in **VERSION**,
   and merge it after CI passes.

3. Update the Helm charts to the new image versions and release the charts as described
   above.

4. Update the release notes in this documentation to describe the fix.
