..
   SPDX-FileCopyrightText: © 2020 Open Networking Foundation <support@opennetworking.org>
   SPDX-License-Identifier: Apache-2.0

.. meta::
   :description: What Aether SD-Core is: an open source 5G mobile core whose central control plane manages user plane functions (UPFs) across many edge clouds.

Introduction
============

SD-Core™ is the Open Networking Foundation™ (ONF)'s open source, flexible, agile,
scalable, and configurable 5G mobile core network solution that enables a
cloud-based Connectivity-as-a-Service. SD-Core builds on and enhances ONF's 4G Open
Mobile Evolved Core (OMEC)™ as well as the free5GC© core network platform. It was
originally released as a dual-mode solution supporting LTE, 5G NSA and 5G SA services
optimized for hybrid-cloud environments.

SD-Core's 5G core is based on the 3GPP Release 18 specifications and implements a subset of
them; see :ref:`5g-compliance` for the supported features.

.. note::
   SD-Core 4G is deprecated. It is still packaged in the Helm charts, but it is no
   longer developed or maintained, and it will be removed in a future release. Use the
   5G core for new deployments.

Its centralized mobile core control plane has been designed to control many UPFs
distributed across many edge clouds around the world. This makes SD-Core the ideal open
source platform to offer cloud-based Private 5G connectivity services to enterprises
as an enabler for Industry 4.0 transformation.

SD-Core provides a rich set of APIs for runtime configurability of each of its services, as well
as supporting subscriber management via third party applications. These APIs provide
extensive telemetry capabilities that enable monitoring, logging, and alerts, with integrated
verification and closed-loop control solutions. With operator and customer facing portals,
SD-Core can be configured for dynamically programmable network slicing, subscriber, QoS
and policy management, providing precise access control for users, devices, data networks
and edge applications.

Key Capabilities
----------------

SD-Core provides the following core capabilities:

- Ensure only authenticated mobile devices have network access
- Provide IP connectivity for data and voice services
- Enforce QoS and network slice policies
- Track user mobility to ensure uninterrupted service
- Monitor and track subscriber usage

.. image:: ../_static/images/SD-Core-Overview.png
  :width: 700px

SD-Core uses OMEC and free5GC as baseline components, integrates the two for dual-mode operation, and provides
significant new functionality to optimize delivery of Connectivity-as-a-Service from the
hybrid cloud. The OMEC-based 4G core, which also provides 5G NSA support, is deprecated
(see the note above); new deployments should use the 5G core.

In order to optimize for the hybrid cloud and to support emerging Industry 4.0 use cases,
SD-Core includes multiple user plane functions (UPFs) to handle different classes of
enterprise traffic:

- **Software-based UPF**: Provides high performance and scalability by leveraging acceleration
  technologies like DPDK, suitable for handling large numbers of devices and flows.

SD-Core also includes an Application Function (AF), which lets an IMS P-CSCF request QoS for
calls from the PCF over N5, and a Non-3GPP Interworking Function (N3IWF), which connects UEs
over untrusted non-3GPP access such as WiFi.

SD-Core is an Integral Part of Aether
--------------------------------------

SD-Core serves as an integral component of Aether, ONF's 5G Connected Edge platform
for private mobile connectivity and edge cloud services. Key integration points include:

- SD-Core provides the 5G connectivity layer
- The SD-Core control plane at the central site manages multiple user plane components
  distributed across Aether Edge sites

.. image:: ../_static/images/Sd-Core-Aether-Integral.jpg
  :width: 700px
