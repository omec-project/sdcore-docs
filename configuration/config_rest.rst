..
   SPDX-FileCopyrightText: © 2020 Open Networking Foundation <support@opennetworking.org>
   SPDX-License-Identifier: Apache-2.0

Configuration using REST Interface
==================================

You can use any tool to generate REST messages to configure SD-Core with
subscribers, device groups, and network slices.

The REST API is served by the WebUI (webconsole) on its ``cfgport``, port 5000 by default. In the
SD-Core Helm charts the WebUI Service is named ``webui``, so the examples below use
``http://webui:5000``. Subscriber APIs are under ``/api``; device group, network slice and inventory
APIs are under ``/config/v1``. POST and PUT requests for device groups and network slices must set
the ``Content-Type: application/json`` header.

When ``enableAuthentication`` is set in the WebUI configuration, every request must carry an
``Authorization: Bearer <token>`` header, with a token obtained from ``POST /login``. Only then does
the WebUI serve ``POST /login`` and the ``/config/v1/account`` endpoints (see
`Other REST Endpoints`_); otherwise they return 404. While no account exists,
``POST /config/v1/account`` needs no token, and the first account it creates is the admin.


Subscriber Configuration
""""""""""""""""""""""""

The example below configures subscriber ``208014567891209`` in SD-Core. You can configure
any number of subscribers using these APIs. SD-Core automatically configures the Network
Function responsible for authentication with the provided details.

**POST Request** - Add a subscriber:

.. code-block:: text

   URL: http://webui:5000/api/subscriber/<imsi-xxx>
   Example: http://webui:5000/api/subscriber/imsi-208014567891209

**Request Body:**

.. code-block:: json

   {
       "plmnID": "20801",
       "opc": "d4416644f6154936193433dd20a0ace0",
       "key": "465b5ce8b199b49faa5f0a2ee238a6bc",
       "sequenceNumber": "96"
   }

The IMSI is taken from the URL. ``opc``, ``key`` and ``sequenceNumber`` are required; a request
without them is refused with HTTP 400. A POST for a subscriber that already exists is refused with
HTTP 409; use PUT, with the same body, to change the keys of an existing subscriber.

**DELETE Request** - Remove a subscriber:

.. code-block:: text

   URL: http://webui:5000/api/subscriber/<imsi-xxx>
   Example: http://webui:5000/api/subscriber/imsi-208014567891209

Device Group Configuration
""""""""""""""""""""""""""

The example below groups multiple IMSIs under one IP domain. The IP domain corresponds
to APN in 4G and DNN in 5G. This configuration includes the UE IP pool and QoS settings
for all users in this group.

**POST Request** - Create a device group:

.. code-block:: text

   URL: http://webui:5000/config/v1/device-group/<group-name>
   Example: http://webui:5000/config/v1/device-group/iot-camera

**Request Body:**

.. code-block:: json

   {
       "imsis": [
           "315010000000001",
           "315010000000002",
           "315010000000003"
       ],
       "site-info": "menlo",
       "ip-domain-name": "pool1",
       "ip-domains": [
           {
               "dnn": "internet",
               "ue-ip-pool": "10.91.0.0/16",
               "dns-primary": "8.8.8.8",
               "dns-secondary": "8.8.4.4",
               "mtu": 1460,
               "ue-dnn-qos": {
                   "dnn-mbr-uplink": 4000000,
                   "dnn-mbr-downlink": 20000000,
                   "bitrate-unit": "bps",
                   "traffic-class": {
                       "name": "platinum",
                       "qci": 9,
                       "arp": 1,
                       "pdb": 300,
                       "pelr": 6
                   }
               }
           }
       ]
   }

``ip-domains`` is a list: add one entry per DNN to give the group's subscribers several DNNs, each
with its own UE IP pool and QoS. Each entry needs a ``dnn``, a DNN may appear only once per group
(ignoring case), and the ``ue-ip-pool`` prefixes of a group must not overlap. Several device groups of a
slice may serve the same DNN. ``bitrate-unit`` is ``bps``, ``Kbps``, ``Mbps`` or ``Gbps``; the
WebUI stores the rates in bps, so a GET returns them with ``bitrate-unit: bps``. An optional
``msisdns`` list gives the subscribers their MSISDNs (GPSI), in the same order as the IMSIs.
``arp`` is the ARP priority level (1 to 15). ``pdb`` and ``pelr`` are accepted and stored,
but no network function currently uses them.

For IMS, an optional ``pcscf-primary`` in an ``ip-domains`` entry sets the P-CSCF IPv4 address that the
SMF gives UEs on that DNN when they ask for one. It needs SMF 4.3.7 or later (Helm charts 6.1.9 or
later). For a DNN without it, the SMF uses its own ``pcscfInfos.ipv4`` setting (``smfcfg.yaml``), as
earlier versions do for every DNN.

.. code-block:: json

   {
       "dnn": "ims",
       "ue-ip-pool": "10.92.0.0/16",
       "pcscf-primary": "10.93.0.10"
   }

**DELETE Request** - Remove a device group:

.. code-block:: text

   URL: http://webui:5000/config/v1/device-group/<group-name>
   Example: http://webui:5000/config/v1/device-group/iot-camera

.. note::
   REST API supports the PUT method to modify or replace device group configuration.
   IMSIs can be added or removed using the PUT method.

.. note::
   The ``traffic-class`` of a device group becomes the subscribed default QoS of its
   subscribers, so its ``qci`` must be a standardized Non-GBR 5QI (5, 6, 7, 8, 9, 10, 69, 70,
   79 or 80, TS 23.501 clause 5.7.2.7). A device group with any other value is rejected.
   When several IP domains apply, the Non-GBR traffic class with the lowest default priority
   level (TS 23.501 Table 5.7.4-1) is used as the default, not the one with the lowest 5QI number.

.. note::
   If UPF is configured to allocate UE addresses, you must add the address pool
   configuration to the UPF deployment (one ``ue_ip_pools`` entry per DNN), even if you
   have already specified the UE address pool in the slice configuration.


Network Slice Configuration
"""""""""""""""""""""""""""

The example below creates a network slice with a set of eNBs/gNBs, UPF, and device groups.

**POST Request** - Create a network slice:

.. code-block:: text

   URL: http://webui:5000/config/v1/network-slice/<slice-name>
   Example: http://webui:5000/config/v1/network-slice/slice1

**Request Body:**

.. code-block:: json

   {
       "slice-id": {
           "sst": "1",
           "sd": "010203"
       },
       "site-device-group": [
           "iot-camera"
       ],
       "site-info": {
           "site-name": "menlo",
           "plmn": {
               "mcc": "315",
               "mnc": "010"
           },
           "gNodeBs": [
               {
                   "name": "menlo-gnb1",
                   "tac": 1
               }
           ],
           "upf": {
               "upf-name": "upf.menlo.aetherproject.org",
               "upf-port": 8805
           }
       }
   }

**DELETE Request** - Remove a network slice:

.. code-block:: text

   URL: http://webui:5000/config/v1/network-slice/<slice-name>
   Example: http://webui:5000/config/v1/network-slice/slice1

.. note::
   Each slice must have a single UPF. Multiple UPFs cannot be added to a single slice.
   One or more access nodes can be added to a slice. Currently, SD-Core does not validate
   access nodes connecting to MME/AMF, but TAC and PLMN validation is performed in the
   core network.

Network Slice with Application Filtering Configuration
\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"

The example below creates a network slice with application filtering enabled.
This configuration restricts traffic to only allow a single application hosted
at address ``10.91.1.3``.

**POST Request** - Create a network slice with application filtering:

.. code-block:: text

   URL: http://webui:5000/config/v1/network-slice/<slice-name>
   Example: http://webui:5000/config/v1/network-slice/slice1

**Request Body:**

.. code-block:: json

   {
        "slice-id":
        {
            "sst": "1",
            "sd": "010203"
        },
        "site-device-group":
        [
            "iot-camera"
        ],
        "site-info":
        {
            "site-name": "menlo",
            "plmn":
            {
                "mcc": "315",
                "mnc": "010"
            },
            "gNodeBs":
           [
               {
                   "name": "menlo-gnb1",
                   "tac": 1
               }
           ],
           "upf":
           {
               "upf-name": "upf.menlo.aetherproject.org",
               "upf-port": 8805
           }
        },
        "application-filtering-rules":
       [
           {
               "rule-name": "rule-1",
               "priority": 5,
               "action": "permit",
               "endpoint": "10.91.1.3",
               "traffic-class":
               {
                   "name": "platinum",
                   "qci": 9,
                   "arp": 1,
                   "pdb": 300,
                   "pelr": 6
               }
           }
       ]
   }

An application filtering rule can also carry a guaranteed bit rate, with ``app-gbr-uplink`` and
``app-gbr-downlink`` alongside the maximum rates ``app-mbr-uplink`` and ``app-mbr-downlink``. The
rates are in the rule's ``bitrate-unit`` and are passed to the PCF in the slice policy. A guarantee
may be set in one direction only. Use a GBR 5QI (for example, 1 to 4, 65 to 67, 71 to 76 or
82 to 90) in the rule's ``traffic-class``; the PCF logs a warning when a guaranteed rate is
configured against a standardized Non-GBR 5QI, since nothing would be guaranteed.

.. code-block:: json

   {
       "rule-name": "voice",
       "priority": 4,
       "action": "permit",
       "endpoint": "10.91.1.4",
       "app-mbr-uplink": 2,
       "app-mbr-downlink": 2,
       "app-gbr-uplink": 1,
       "app-gbr-downlink": 1,
       "bitrate-unit": "Mbps",
       "traffic-class":
       {
           "name": "voice",
           "qci": 1,
           "arp": 2,
           "pdb": 100,
           "pelr": 2
       }
   }

A rule can also carry charging data for its PCC rule, which the PCF passes to the SMF from PCF 3.2.4
(Helm charts 6.1.9). The SMF does not charge for traffic with it yet:

.. code-block:: json

   "charging-data": {
       "rating-group": 10,
       "service-id": 1,
       "online": false,
       "offline": true,
       "metering-method": "VOLUME"
   }

``rating-group`` is required and must be greater than 0. ``service-id`` is optional (0 means none).
``online`` and ``offline`` are optional; when both are set they must differ, and when left out the
PDU session's default charging method applies. ``metering-method`` is ``DURATION``, ``VOLUME``,
``DURATION_VOLUME`` or ``EVENT``.

Request Validation
""""""""""""""""""

The WebUI refuses a device group or network slice that the core or the UPF could not apply, with
HTTP 400 and a message naming the problem:

- A device group or network slice name that does not start with a letter or contains characters
  other than letters, digits, ``-`` and ``_``. The same applies to gNB names; a gNB TAC must be
  between 1 and 16777215.
- A device group ``traffic-class`` whose ``qci`` is not a standardized Non-GBR 5QI (see the note
  above), or a negative or too large device group rate.
- A device group ``ip-domains`` entry without a ``dnn``, or with a DNN that is not valid (TS 23.003
  clause 9.1.1: dot-separated labels of letters, digits and hyphens, each starting and ending with a
  letter or digit, at most 62 characters, not starting with ``rac``, ``lac``, ``sgsn`` or ``rnc`` and
  not ending in ``.gprs``). A DNN listed twice in one group (case is ignored), a ``ue-ip-pool`` that is
  not an IP prefix, or overlapping pools in one group. These checks need WebUI 3.1.7 or later (Helm
  charts 6.1.9 or later).
- An application filtering rule without a ``traffic-class``.
- A rule rate (``app-mbr-*``, ``app-gbr-*``) that is negative or above 2147483647 bps (about
  2.1 Gbps) once converted from its ``bitrate-unit``.
- For TCP (6) and UDP (17) rules, a port range that is out of order, outside 0 to 65535, or wider
  than 100 ports. Leaving both ports at 0 matches any port.
- A rule ``endpoint`` that is not an IP address, an IP prefix or ``any``.
- Invalid ``charging-data`` (see above).
- A slice PLMN with only one of MCC and MNC set, a change to the PLMN of an existing slice, or a
  device group IMSI that does not start with the slice's MCC and MNC.
- A slice that would give its UPF more than 8 distinct rule shapes. A shape is the combination of
  an endpoint's prefix length, whether a protocol is set and whether a port is set. Raise the limit
  with ``upf-rule-shape-limit`` (up to 128) in the WebUI configuration. From UPF 2.6.4, which the
  Helm charts deploy, the UPF looks these rules up by UE address, and every filter the WebUI writes
  matches the UE address exactly (``to assigned``), so they use no masks of the UPF's rule lookup
  table and ``pdr_lookup_max_masks`` does not need to change. On an older UPF, each shape uses two
  masks, one per direction, so raise ``pdr_lookup_max_masks`` in the UPF's ``upf.jsonc`` with the
  limit (see :doc:`config_upf`).

Other REST Endpoints
"""""""""""""""""""""

.. list-table::
   :header-rows: 1
   :widths: 15 45 40

   * - Method
     - Path
     - Purpose
   * - GET
     - ``/api/subscriber``, ``/api/subscriber/<imsi-xxx>``
     - List subscribers, or read one
   * - PUT
     - ``/api/subscriber/<imsi-xxx>``
     - Change an existing subscriber's keys
   * - GET
     - ``/api/registered-ue-context``, ``/api/registered-ue-context/<supi>``
     - Registered UE contexts, read from the AMF
   * - GET
     - ``/api/ue-pdu-session-info/<smContextRef>``
     - PDU session details, read from the SMF
   * - GET
     - ``/config/v1/device-group``, ``/config/v1/device-group/<group-name>``
     - List device groups, or read one
   * - PUT
     - ``/config/v1/device-group/<group-name>``
     - Replace a device group
   * - GET
     - ``/config/v1/network-slice``, ``/config/v1/network-slice/<slice-name>``
     - List network slices, or read one
   * - PUT
     - ``/config/v1/network-slice/<slice-name>``
     - Replace a network slice
   * - GET, POST
     - ``/config/v1/inventory/gnb``
     - List or add gNBs in the inventory
   * - PUT, DELETE
     - ``/config/v1/inventory/gnb/<gnb-name>``
     - Change or remove a gNB
   * - GET, POST
     - ``/config/v1/inventory/upf``
     - List or add UPFs in the inventory
   * - PUT, DELETE
     - ``/config/v1/inventory/upf/<upf-hostname>``
     - Change or remove a UPF
   * - GET, POST
     - ``/config/v1/account``
     - List user accounts (admin only), or create one (admin only, except the first account)
   * - GET, DELETE
     - ``/config/v1/account/<username>``
     - Read a user account (admin, or that user), or delete it (admin only; an admin account
       cannot be deleted)
   * - POST
     - ``/config/v1/account/<username>/change_password``
     - Change a user's password (admin, or that user)

.. note::
   ROC (Runtime Operational Controller) uses these REST APIs to configure SD-Core. ROC provides
   a user-friendly web portal to manage network slices and devices. For more information,
   refer to the `Aether documentation <https://docs.aetherproject.org/>`_.
