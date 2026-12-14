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

* ``release-image``: builds the container image and publishes it, tagged ``rel-X.Y.Z`` (for
  example ``5gc-amf:rel-3.3.4``), to the ``omec-project`` packages on GitHub
  (https://github.com/orgs/omec-project/packages). The Helm charts reference images by this tag.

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
``rel-X.Y`` in the component repositories, where ``X.Y`` is the component's own major and minor
version, not the SD-Core release. When a release raises a component's major or minor version,
the ``tag-github`` job sets ``release_branch`` and reports the previous version line as
``version_branch``, without the ``rel-`` prefix: AMF moving from ``2.2.4-dev`` to ``3.0.0``
reports ``2.2``, and the branch for AMF 2.2.x is ``rel-2.2``. No release workflow uses these
outputs, so the job creates no branch; maintainers create release branches by hand. Find the
branch from the version of the component you are fixing (the image tag the charts reference), not
from the SD-Core release number.

A release branch should start at the latest ``vX.Y.Z`` tag of its line. AMF's ``rel-2.x``
branches start later, at the commit that set the next version: ``rel-2.2`` points at ``v3.0.0``,
not ``v2.2.3``, so it already contains the 3.0 changes.

In the component repositories, the ``push.yml`` and ``main.yml`` workflows trigger only on
``main``, and a release branch keeps that setting from the commit it was cut from (AMF's
``rel-2.2`` does). On such a branch, a pull request gets no CI, and merging a **VERSION** change
creates neither the tag nor the image. To release a fix for an earlier release:

1. Merge the fix to ``main`` first, when it applies there too.

2. Make sure ``rel-X.Y`` exists and starts at the line's latest tag. If it does not exist, a
   maintainer creates it from that tag, for example for AMF 2.2.x:

   .. code-block:: bash

      git push origin v2.2.3^{commit}:refs/heads/rel-2.2

   If it exists but starts after that tag, as AMF's ``rel-2.x`` branches do, don't build the fix
   on it. Moving it back to the tag rewrites a shared branch, so the repository maintainers
   decide whether to do it, and branch protection may require an administrator. Before resetting,
   list the commits the reset would remove from the branch, those after the tag:

   .. code-block:: bash

      git fetch origin --tags && git log --oneline v2.2.3..origin/rel-2.2

   Check each one, including any that were also merged to ``main``: a fix meant for the X.Y line
   must be cherry-picked back onto the branch after the reset. For AMF's ``rel-2.2`` the list is
   the ``2.2.4-dev`` version bump, a dependency-update setting and the Release 18 upgrade (``v3.0.0``),
   none of them a 2.2.x fix.

3. On the ``rel-X.Y`` branch, add the branch to the ``branches`` lists of ``main.yml``
   (``pull_request`` and ``push``) and ``push.yml`` (``push``), so pull requests to the branch
   run CI and a **VERSION** change on it runs the release pipeline.

   Also check which version of the ``omec-project/.github`` reusable workflows ``push.yml`` pins.
   Before v0.0.34, ``tag-github`` creates the tag on the repository's default branch instead of
   on the commit that triggered it, so on a release branch it would tag ``main``; AMF's
   ``v2.2.3`` and ``rel-2.2`` pin v0.0.26. Take ``push.yml`` from ``main`` (AMF's pins v0.1.7) and
   add the branch to it. With that version, ``tag-github`` tags and ``release-image`` builds the
   commit that triggered the run, and ``update-version`` opens its pull request against the
   release branch.

4. Cherry-pick the fix to the branch, set **VERSION** to the next patch version of that line
   (for example ``2.2.4`` after ``v2.2.3``), and merge it after CI passes.

5. Check that the release pipeline created the ``vX.Y.Z`` tag on the merged commit of the
   release branch, not on ``main``, and published the ``rel-X.Y.Z`` image. For example,
   ``git ls-remote origin refs/tags/v2.2.4 refs/heads/rel-2.2`` should show the same commit
   for both. Don't update the charts until the image is published.

6. Update the Helm charts to the new image version and release the charts as described above.

7. Update the release notes in this documentation to describe the fix.
