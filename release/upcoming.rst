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

    - SD-Core 4G is deprecated. It is still packaged in the Helm charts, but it is no longer
      developed or maintained, and it will be removed in a future release. See
      :ref:`deployment_4G_guide`.
    - The Helm charts (6.x) no longer bundle the Bitnami MongoDB and Kafka charts. MongoDB is
      deployed through the MongoDB Controllers for Kubernetes operator (on by default, with
      authentication always on), and Kafka, when enabled, through the Strimzi Kafka Operator.
      Both operators are cluster prerequisites; see :ref:`deployment_5G_guide`.
    - New Application Function (AF) for IMS: the P-CSCF asks it for QoS on a call over a
      northbound HTTP API, and it creates, updates and deletes the application session at the
      PCF (N5).
    - SD-Core has been tested on Intel Xeon server platforms (Ice Lake, Granite Rapids and
      Granite Rapids-D) and on Intel client platforms such as Panther Lake. See
      :ref:`deployment_5G_guide`.
    - Container images now default to a non-root user (UID 1000).
    - The control-plane charts run the network functions as UID 1000 also with core dumps
      enabled (``config.coreDump.enabled``): only the core dump init container runs as root.
      MetricFunc and UPF-Adapter now get the core dump setup too.
    - The ``bess-upf`` chart refuses to render a ``cpiface`` that sets both ``ue_ip_pool`` and
      ``ue_ip_pools``, which the UPF would reject at startup.
    - The SMF no longer exposes ``pprof`` on its metrics port. Profiling is opt-in
      (``debugProfilePort``) and bound to ``127.0.0.1`` only.
    - gNBSim's HTTP server listens on the loopback address by default.
    - The charts apply each network function's resource requests and limits by default
      (``resources.enabled: true``); set it to ``false`` on small test machines.
    - MongoDB runs two data members and an arbiter by default, so the database keeps a primary
      while a member moves.
    - The Kafka resources use Strimzi's ``kafka.strimzi.io/v1`` API, so the Strimzi operator
      must serve it. The default Kafka version (4.3.2) needs Strimzi 1.3.1 or later.
    - The ``bess-upf`` chart enables End Marker (``enable_end_marker``), so End Marker packets go
      out on the old N3 tunnel after a path switch.
    - The AMF Service can set ``externalTrafficPolicy``, so the AMF sees each gNB's real address
      on N2.
    - The network functions, WebUI, simapp, MetricFunc, UPF-Adapter and SCTPLB run as PID 1 in
      their containers, so they receive SIGTERM directly and shut down cleanly.
    - Every chart takes its version from the repository's single ``VERSION`` and is published to
      ``oci://ghcr.io/omec-project``.
    - A Helm chart for the Aether IMS (P-CSCF, I-CSCF and S-CSCF) is published from the new
      ``ims-helm-charts`` repository, and OnRamp has an IMS deployment component.

UPF
"""

    - The UPF's slice rate API (``/v1/config/network-slices``) is off by default
      (``cpiface.enable_slice_config_api``), since it has no authentication, and it answers with an
      error when the datapath refuses or does not confirm the slice meter (UPF 2.6.8, Helm charts 6.1.9).
    - The UPF keeps its gRPC connection to BESS ready when idle (UPF 2.6.8).
    - The UPF can act as the Lawful Interception point of interception for content (CC-POI): the
      SMF tasks it over ``LI_T3`` and asks for duplication with the PFCP ``DUPL`` apply-action, and the UPF
      delivers the copies over X3 (ETSI TS 103 221). It is off unless the UPF configuration has an
      ``li`` block, and it needs an SMF that supports it, which is not released yet (UPF 2.7.0, Helm
      charts 6.2.0). See the `LI README <https://github.com/omec-project/util/blob/main/li/README.md>`_.
    - The ``upf-bess`` and ``upf-pfcp`` images must be at the same version from UPF 2.7.0: a mismatch
      makes every forwarding rule fail (Helm charts 6.2.0 set both).
    - The UPF's slice rate API (``/v1/config/network-slices``) no longer applies a request it
      refused as malformed (UPF 2.6.7, Helm charts 6.1.8). Before, such a request also set an
      unlimited slice meter.
    - UE IP addresses can be allocated from one pool per DNN (``ue_ip_pools``), selected by the
      Network Instance of the PDI. The single ``ue_ip_pool`` setting is deprecated. An exhausted
      pool is answered with PFCP cause 79.
    - Optional usage reporting for the URRs the SMF provisions (``enable_usage_reporting``),
      including final reports with the ``TERMR`` trigger on session deletion and URR removal.
    - PFCP robustness fixes: 24-bit sequence number wrap-around, retransmitted Session
      Deletion Requests, and PSREI on re-association when session retention is requested.
    - URR volume quotas are enforced: traffic is dropped at the URR's QER gate while its quota
      is exhausted, and the report carries the ``VOLQU`` trigger.
    - ``pdr_lookup_max_masks`` sets how many distinct rule masks the PDR lookup holds (1 to 256;
      0 or unset keeps the default of 16), and the PDR lookup now finds rules by UE address: a
      rule that matches the UE address exactly takes no mask.
    - A config-driven traffic generator (``conf/pktgen.jsonc``) for benchmarking the data path.

Control Plane
"""""""""""""

    - Simapp applies changes to its ConfigMap while it runs (simapp 1.10.2 and Helm charts 6.1.9; not
      for the deprecated and unmaintained 4G core). It sends subscribers, then device groups, then
      network slices, sends again what the WebUI refused with the next change, and now notices DNS
      server changes. See :doc:`../configuration/config_simapp`.
    - WebUI refuses device group ``ip-domains`` entries without a valid DNN, a DNN listed twice in a
      group, and invalid or overlapping UE IP pools, and lists each DNN of a slice once
      (WebUI 3.1.7, Helm charts 6.1.9).
    - SMF can give UEs a P-CSCF address per DNN (``pcscf-primary``; SMF 4.3.7, Helm charts 6.1.9).
    - SMF keeps UE addresses in use reserved when its configuration changes and, with the DB store,
      after a restart (SMF 4.3.7).
    - SMF no longer sends the UPF changes for data paths that are not active, reports to the PCF
      whether PCC rules added or changed in an established session took effect, and acts on
      5GSM STATUS messages from the UE (SMF 4.3.7).
    - PCF takes the ARP preemption settings of the session rule from the subscription, and binds an
      application session only to a PDU session of the UE that the request names (PCF 3.2.4).
    - PCF fixes for IMS calls: precedence and identifiers of media rules, uplink packet filters, and
      event reports to the AF (PCF 3.2.4).
    - Simapp can set guaranteed bit rates (``app-gbr-uplink``, ``app-gbr-downlink``) and
      ``charging-data`` on application filtering rules (simapp 1.10.1, Helm charts 6.1.8); before,
      only the REST API could.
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
    - SMF runs the network-requested PDU session modification procedure end to end (with
      ``T3591``), acts on both the UE's and the radio's answers, and answers UE-requested
      modifications. It sends the ``gNB-QosInformation`` IE, skips modifications for policy
      decisions that change nothing, and tells the PCF when the UPF allocates a different UE
      address.
    - An application filtering rule can carry charging data (``charging-data``: rating group,
      service ID, online/offline, metering method), which the PCF passes to the SMF in the PCC
      rule (PCF 3.2.4, Helm charts 6.1.9); the SMF does not charge with it yet.
      The ``openapi`` module adds an ``Nchf_ConvergedCharging`` client.
    - WebUI refuses slices a UPF could not install: port ranges that are out of order, outside
      0-65535 or wider than 100 ports, and more distinct rule shapes per UPF than
      ``upf-rule-shape-limit`` allows (default 8, at most 128).
    - AMF sends ``HandoverPreparationFailure`` for unknown or unsupported handover targets, and
      validates a Path Switch Request before moving the UE to the target RAN.
    - PCF sums the bandwidth of IMS media components, and accepts the TS 29.514
      ``ascReqData`` wrapper in application session PATCH requests.
    - UDR implements ``GET /policy-data/bdt-data``.
    - Several fixes to session handling in SMF, PCF, UDM, UDR and NSSF, including SMF PFCP
      panic containment and UDR returning HTTP 500 when database writes fail.

Security
""""""""

    - The network functions log TLS session keys only when ``SSLKEYLOGFILE`` is set.
    - WebUI no longer writes MongoDB passwords to its logs.
    - WebUI (from 3.1.6) and simapp (from 1.10.1) no longer write subscribers' OPc, OP and Key to
      their logs. The Helm charts use these versions from 6.1.8.
    - N3IWF protects against half-open IKE SA floods with a timeout, and fixes nil-dereference
      and integer-overflow bugs in IKE and NGAP parsing.
    - gNBSim enforces NAS integrity checks and bounds downlink message decoding.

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

    - Xn handover profile (multiple gNBs in one gNBSim and an N2 handover profile are
      already supported; see :ref:`gNB-Simulator`)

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
