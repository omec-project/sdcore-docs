..
   SPDX-FileCopyrightText: © 2022 Open Networking Foundation <support@opennetworking.org>
   SPDX-License-Identifier: Apache-2.0

.. _sdcore-qos:

QoS Support Overview
==============================

.. image:: ../_static/images/SDCore_Access_Control.png
  :width: 700px
  :align: center

Below config snapshot shows how to configure application filtering in the network slice.
Each application filter in the network slice can have action either ``permit`` or ``deny``.
Each application filtering rule can also have its own QoS rates. The QoS rates in a device group
are per-UE limits.

.. code-block:: yaml

   config:
     simapp:
       cfgFiles:
         simapp.yaml:
           configuration:
             sub-provision-endpt:
               addr: webui
               port: 5000
             subscribers:
             - ueId-start: "208014567891201"
               ueId-end: "208014567891211"
               plmnId: "20801"
               opc: "d4416644f6154936193433dd20a0ace0"
               op: ""
               key: "465b5ce8b199b49faa5f0a2ee238a6bc"
               sequenceNumber: 96
             device-groups:
             - name:  "oaisim-user"
               imsis:
                 - "208014567891201"
                 - "208014567891202"
               ip-domain-name: "pool1"
               ip-domains:
                 - dnn: internet
                   dns-primary: "8.8.8.8"
                   mtu: 1460
                   ue-ip-pool: "172.250.0.0/16"
                   ue-dnn-qos:
                     dnn-mbr-downlink: 20000000
                     dnn-mbr-uplink: 4000000
                     bitrate-unit: bps
                     traffic-class:  #default bearer QCI/ARP
                       name: "platinum"
                       qci: 9
                       arp: 1
                       pdb: 300
                       pelr: 6
               site-info: "aiab"
             network-slices:
             - name: "default"
               slice-id:
                 sd: "010203"
                 sst: 1
               site-device-group:
               - "oaisim-user"
               application-filtering-rules:
               - rule-name: "allow-app-1"
                 priority: 250
                 action: permit
                 endpoint: "10.0.0.0/8"
                 protocol: 6
                 dest-port-start: 20005
                 dest-port-end: 20005
                 app-mbr-uplink: 1000000
                 app-mbr-downlink: 20000000
                 bitrate-unit: bps
                 traffic-class:
                   name: "platinum"
                   qci: 9
                   arp: 1
                   pdb: 300
                   pelr: 6
               - rule-name: "allow-app-2"
                 priority: 251
                 action: permit
                 endpoint: "172.16.0.0/16"
                 protocol: 6
                 dest-port-start: 20005
                 dest-port-end: 20005
                 app-mbr-uplink: 1000000
                 app-mbr-downlink: 30000000
                 bitrate-unit: bps
                 traffic-class:
                   name: "platinum"
                   qci: 9
                   arp: 1
                   pdb: 300
                   pelr: 6
               site-info:
                 gNodeBs:
                 - name: "aiab-gnb1"
                   tac: 1
                 plmn:
                   mcc: "208"
                   mnc: "01"
                 site-name: "aiab"
                 upf:
                   upf-name: "upf"
                   upf-port: 8805

.. note::
   Simapp can also set a rule's guaranteed bit rates (``app-gbr-uplink``, ``app-gbr-downlink``)
   and ``charging-data``, with the same fields and checks as the REST API (see :doc:`config_rest`).

BESS UPF Slice rate Configuration
----------------------------------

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
