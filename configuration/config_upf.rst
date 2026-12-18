..
   SPDX-FileCopyrightText: © 2022 Open Networking Foundation <support@opennetworking.org>
   SPDX-License-Identifier: Apache-2.0

UPF Configuration
=================

Below you may find some of the upf override configuration.

Bess default values `can be found here <https://github.com/omec-project/sdcore-helm-charts/blob/main/bess-upf/values.yaml>`_

PFCP Dump Examples
------------------

This contains ``values.yaml`` snippets to enable the PFCP raw-dump
feature for debugging parse errors in the ``pfcp-agent`` container.

Use transient storage (empty dir)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. code-block:: yaml

  config:
    upfDump:
      enabled: true
      dir: /var/log/upf/pfcp_dumps
      upfName: my-upf-instance
      maxBytes: 104857600  # 100 MiB total per-instance
      maxFiles: 1000
      toLog: false
      persistence:
        enabled: false

This will mount an ``emptyDir`` into the pod at ``/var/log/upf/pfcp_dumps`` and
the runtime will prune files when the directory exceeds ``maxBytes`` or
``maxFiles``.

Use persistent storage (PVC)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. code-block:: yaml

  config:
    upfDump:
      enabled: true
      dir: /var/log/upf/pfcp_dumps
      upfName: upf-01
      maxBytes: 1073741824  # 1 GiB
      maxFiles: 10000
      toLog: false
      persistence:
        enabled: true
        size: 10Gi
        storageClass: fast-ssd

This configuration will cause the chart to create a PersistentVolumeClaim named
``<upfName>-pfcp-dump-pvc`` (``upf-01-pfcp-dump-pvc`` here, or ``<release>-pfcp-dump-pvc`` when
``upfName`` is empty) and mount it into the ``pfcp-agent`` container at the configured ``dir``.

Notes
^^^^^

- ``maxBytes`` and ``maxFiles`` are enforced by the UPF process (pruning).
  Set either to ``0`` to disable that limit.
- ``toLog=true`` will also emit base64-encoded dumps to application logs — be
  careful in high-throughput environments.

UPF Address Pool
-----------------

Below config is basic minimal config which has UE address pool configuration.
When ``enable_ue_ip_alloc`` is set, the UPF allocates UE addresses from one pool per DNN,
listed in ``ue_ip_pools``.

.. code-block:: yaml

   config:
     upf:
       cfgFiles:
         upf.jsonc:
           mode: af_packet  #this mode means no dpdk
           hwcksum: true
           log_level: "trace"
           gtppsc: true #extension header is enabled in 5G. Sending QFI in pdu session extension header
           measure_upf: false #enable packet processing time
           cpiface:
             dnn: "internet" #keep it matching with Slice dnn
             hostname: "upf"
             #http_port: "8080"
             enable_ue_ip_alloc: true # if true then it means UPF allocates address from below pools
             ue_ip_pools: # one pool per DNN, used if enable_ue_ip_alloc is set to true
               - dnn: "internet"
                 pool: "172.250.0.0/16"
               - dnn: "ims"
                 pool: "172.251.0.0/16"

- The pool is selected by the Network Instance IE of the PDI that the SMF sends. Matching is
  case-insensitive, and a trailing dot or an APN/DNN Operator Identifier suffix (for example
  ``.mnc001.mcc001.gprs``, or ``.nid<NID>.mnc001.mcc001.gprs`` for an SNPN) is ignored.
  A PDI without a Network Instance uses the pool only when a single pool is configured.
- Pools must be IPv4 CIDRs of at least a ``/30``, must not overlap, and each DNN may appear only once.
- A session whose Network Instance matches no pool is rejected, as is one whose PDRs would take
  addresses from two pools. When a pool runs out of addresses, the UPF answers the session request
  with PFCP cause 79 (*All dynamic addresses are occupied*).

.. note::
   The single ``ue_ip_pool`` string is deprecated. When it is set alone, it is used as the pool of
   ``cpiface.dnn`` (or ``internet`` if unset) and of every other Network Instance, and the UPF logs
   a warning. Setting both ``ue_ip_pool`` and ``ue_ip_pools`` is a configuration error.

Usage Reporting (URR)
---------------------

The UPF can measure the usage of the Usage Reporting Rules (URRs) that the SMF provisions and send
usage reports (TS 29.244 clause 5.2.2) in PFCP Session Report Requests. It is off by default; when it
is off, URRs are ignored. Usage reporting needs per-flow measurement (``measure_flow``).

.. code-block:: yaml

   config:
     upf:
       cfgFiles:
         upf.jsonc:
           measure_flow: true
           enable_usage_reporting: true
           # urr_poll_interval: "5s" # how often URR usage is read from the datapath (at least "1s")

- Supported reporting triggers are periodic, volume threshold, time threshold and volume quota
  (``VOLQU``). A session message with a URR that asks for anything else (another trigger, a time
  quota, event measurement, and so on) is refused with cause *Rule creation/modification Failure*; a
  usage report query is refused with *Service not supported*.
- When a URR's volume quota is exhausted, the UPF reports it with the ``VOLQU`` trigger and drops the
  URR's traffic at the application QER gate until the SMF grants a new quota or removes the URR.
- When a session is deleted, or a URR is removed by a session modification, the UPF sends the final
  usage of each URR in the response with the ``TERMR`` trigger.


Slice rate Configuration
------------------------

.. code-block:: yaml

   config:
     upf:
       cfgFiles:
         upf.jsonc:
           # Default global rate limits. Can be changed at runtime via BESS gRPC.
           slice_rate_limit_config:
             # Uplink
             n6_bps: 1000000000 # 1Gbps
             n6_burst_bytes: 12500000 # 10ms * 1Gbps
             # Downlink
             n3_bps: 1000000000 # 1Gbps
             n3_burst_bytes: 12500000 # 10ms * 1Gbps

.. note::
  The UPF can also change the slice meter at runtime through an HTTP API (``POST`` or ``PUT``
  ``/v1/config/network-slices`` on ``http_port``, 8080 by default). From UPF 2.6.8 (Helm charts
  6.1.9) the API is off by default: set ``enable_slice_config_api: true`` under ``cpiface`` to serve
  it. It has no authentication and shares its port with ``/metrics``, so anyone who can reach the
  metrics can change the rate limit. It answers 201 once the datapath has installed the meter, and
  500 or 504 when the datapath refused it or did not confirm it.

UPF Enable dpdk & sriov
------------------------

The current ``bess-upf`` chart configures the access and core network attachments
independently, so ``cniPlugin`` and PF interface selection are set per interface.

.. code-block:: yaml

   config:
     upf:
       # Enable privileged when run from VM with sriov support
       privileged: false
       hugepage:
         enabled: true
       sriov:
         enabled: true
       access:
         cniPlugin: vfioveth
         iface: ens801f0
         # Provide sriov resource name when sriov is enabled
         resourceName: "intel.com/intel_sriov_vfio"
       core:
         cniPlugin: vfioveth
         iface: ens801f1
         # Provide sriov resource name when sriov is enabled
         resourceName: "intel.com/intel_sriov_vfio"
       cfgFiles:
         upf.jsonc:
           mode: dpdk
