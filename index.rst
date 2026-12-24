..
   SPDX-FileCopyrightText: 2022-present Intel Corporation
   SPDX-FileCopyrightText: © 2020 Open Networking Foundation <support@opennetworking.org>
   SPDX-License-Identifier: Apache-2.0

.. meta::
   :description: Aether SD-Core is an open source, cloud native 5G core based on 3GPP Release 18, for private 5G networks on Kubernetes.

Aether SD-Core: open source 5G core
===================================

The SD-Core project is a 5G disaggregated mobile core optimized for public
cloud deployment in concert with distributed edge clouds. It exposes standard 3GPP interfaces
enabling use of SD-Core as a conventional mobile core. SD-Core is an integral component
of Aether, the Linux Foundation's open source platform for
private 5G connectivity and edge cloud services. It can be rapidly deployed
pre-integrated with Aether, as a standalone 5G mobile core, or as control and
dataplane (UPF) components integrated into custom designed solutions. This range
of versatility makes the open source SD-Core platform ideally suited for the
broadest range of use cases and deployment scenarios.

SD-Core is based on the 3GPP Release 18 specifications, the first 5G-Advanced release. It
implements a subset of Release 18; see :ref:`5g-compliance` for the supported features.

.. note::
   SD-Core 4G is deprecated. It is still packaged in the Helm charts, but it is no
   longer developed or maintained, and it will be removed in a future release. Use the
   5G core for new deployments.

SD-Core is ideally suited for:

- Small carriers
- Private enterprise 5G networks
- Research communities and universities studying 3GPP 5G technologies


Getting Started with SD-Core
----------------------------

Learn more about SD-Core:

- `SD-Core Website <https://aetherproject.org/sd-core/>`_
- `SD-Core Whitepaper <https://aetherproject.org/wp-content/uploads/sites/11/2024/05/SD-Core-Technical-White-Paper-FINAL-1.pdf>`_
- `SD-Core Webinar <https://www.youtube.com/watch?v=-eQzbSxXgSU>`_
- `SD-Core source code <https://github.com/omec-project>`_
- `SD-Core Public Folder <https://drive.google.com/drive/folders/1dM5b0B65LkQQ0dGK1m-iIceRJfAASEm1>`_


Community
---------

SD-Core is developed on `GitHub <https://github.com/omec-project>`_. To report a problem or
contribute a change, open an issue or a pull request in the repository it belongs to.

Stay in touch by joining:

- `SD-Core mailing list <https://groups.google.com/a/opennetworking.org/g/sdcore-announce>`_
- ``#sdcore-dev`` channel in `Aether Community Slack <https://aether5g-project.slack.com>`_


.. toctree::
   :maxdepth: 2
   :caption: Overview
   :hidden:
   :glob:

   overview/introduction.rst
   overview/architecture.rst
   overview/3gpp-compliance-5g.rst
   overview/3gpp-compliance-4g.rst
   overview/faq.rst
   glossary.rst

.. toctree::
   :maxdepth: 2
   :caption: Configuration
   :hidden:
   :glob:

   configuration/config.rst
   configuration/config_rest.rst
   configuration/config_simapp.rst
   configuration/application_filtering.rst
   configuration/qos_config.rst
   configuration/config_upf.rst

.. toctree::
   :maxdepth: 2
   :caption: Deployment
   :hidden:
   :glob:

   deployment/deployment4G.rst
   deployment/deployment5G.rst
   deployment/deploymentupf.rst

.. toctree::
   :maxdepth: 2
   :caption: Design
   :hidden:
   :glob:

   design/design-smf.rst
   design/design-amf.rst
   design/design-metricfunc.rst

.. toctree::
   :maxdepth: 2
   :caption: Developer Guide
   :hidden:
   :glob:

   developer/gnbsim.rst
   developer/rogue-subscriber.rst
   developer/auto-scaling-5g-nfs.rst

.. toctree::
   :maxdepth: 2
   :caption: Troubleshooting Guide
   :hidden:
   :glob:

   troubleshooting/flowchart.rst

.. toctree::
   :maxdepth: 3
   :caption: Test Automation
   :hidden:
   :glob:

   testing/about_system_tests
   testing/sdcore_testing
   testing/acceptance_specification

.. toctree::
   :maxdepth: 2
   :caption: Releases
   :hidden:
   :glob:

   release/1*
   release/upcoming.rst
   release/process.rst
