..
   SPDX-FileCopyrightText: © 2020 Open Networking Foundation <support@opennetworking.org>
   SPDX-License-Identifier: Apache-2.0

SD-Core Next Release
========================

This page summarizes the changes merged since the last published release notes, and the
features planned next.

Recent Changes
--------------

Deployment
""""""""""

    - The Helm charts (6.x) no longer bundle the Bitnami MongoDB and Kafka charts. MongoDB is
      deployed through the MongoDB Controllers for Kubernetes operator (on by default, with
      authentication always on), and Kafka, when enabled, through the Strimzi Kafka Operator.
      Both operators are cluster prerequisites; see :ref:`deployment_5G_guide`.
    - New Application Function (AF) for IMS: the P-CSCF asks it for QoS on a call over a
      northbound HTTP API, and it creates, updates and deletes the application session at the
      PCF (N5).
    - Container images now default to a non-root user (UID 1000).
    - The control-plane charts run the network functions as UID 1000 also with core dumps
      enabled (``config.coreDump.enabled``): only the core dump init container runs as root.
      MetricFunc and UPF-Adapter now get the core dump setup too.
    - The ``bess-upf`` chart refuses to render a ``cpiface`` that sets both ``ue_ip_pool`` and
      ``ue_ip_pools``, which the UPF would reject at startup.
    - The SMF no longer exposes ``pprof`` on its metrics port. Profiling is opt-in
      (``debugProfilePort``) and bound to ``127.0.0.1`` only.
    - gNBSim's HTTP server listens on the loopback address by default.

UPF
"""

    - UE IP addresses can be allocated from one pool per DNN (``ue_ip_pools``), selected by the
      Network Instance of the PDI. The single ``ue_ip_pool`` setting is deprecated. An exhausted
      pool is answered with PFCP cause 79.
    - Optional usage reporting for the URRs the SMF provisions (``enable_usage_reporting``),
      including final reports with the ``TERMR`` trigger on session deletion and URR removal.
    - PFCP robustness fixes: 24-bit sequence number wrap-around, retransmitted Session
      Deletion Requests, and PSREI on re-association when session retention is requested.

Control Plane
"""""""""""""

    - NRF signs OAuth2 access tokens with a configured asymmetric key (``accessTokenKey``), and
      the NF instances query returns a TS 29.510 UriList with paging.
    - AMF requires the TS 29.509 link names in the AUSF authentication response; the legacy
      ``link`` fallback was removed.
    - AUSF and WebUI discover the UDM through ``nfServiceList`` as well as the deprecated
      ``nfServices``.
    - Network functions use shared NRF registration, NRF client and configuration polling
      packages, and a shared logger.
    - PCF carries guaranteed bit rates (``app-gbr-uplink``/``app-gbr-downlink``) from the slice
      policy, classifies GBR 5QIs per TS 23.501 Table 5.7.4-1, and warns when a guaranteed rate
      is configured against a Non-GBR 5QI.
    - WebUI requires the default 5QI of a device group to be a standardized Non-GBR 5QI and
      picks the default by priority level.
    - Several fixes to session handling in SMF, PCF, UDM, UDR and NSSF, including SMF PFCP
      panic containment and UDR returning HTTP 500 when database writes fail.

Roadmap
-------

Metrics Support
"""""""""""""""

     - Creating SD-Core metrics dashboard for 5G
     - Should handle multiple instances of AMF, SMF
     - Example statistics could be - `Number of UEs, UE status, UPFs status, gNB status, UE details`

Extensions of AMF, SMF Cloud Native Support
"""""""""""""""""""""""""""""""""""""""""""

    - Robustness test with multiple AMF, SMF
    - Auto scale AMF, SMF with CPU/Memory/Custom metrics
    - Adding SBI Load Balancer
    - Multiple instances of SCTP LBs
    - Multiple instances of UPF adapter

Cloud Native UPF
""""""""""""""""

    - Running multiple instances of UPF
    - Storing states in DB

gNBSim Features
"""""""""""""""

    - Running multiple gNodeBs under same gNBSim container
    - gNodeB handover support

NRF Notification
""""""""""""""""

    - NRF discovery result cache support
    - NRF notification integration in AMF, SMF
    - SCTPLb to use NRF notification, discovery APIs (postponed)
    - Distributed Resource Sharing Module (DRSM) to use NRF notification & discovery APIs
    - UPF Adapter to use NRF notification & discovery APIs

Redundancy Events
"""""""""""""""""

    - Testing restart of Sctplb
    - Testing restart of upf adapter
    - Testing restart of metric function

.. note::
   Some of the features mentioned above are stretch goals and we rely on community members to
   submit the code. There is chance that some of the code may not be able to make it to next
   release.
