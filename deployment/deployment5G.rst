..
   SPDX-FileCopyrightText: 2023-present Intel Corporation
   SPDX-FileCopyrightText: © 2020 Open Networking Foundation <support@opennetworking.org>
   SPDX-License-Identifier: Apache-2.0

.. meta::
   :description: How to deploy the Aether SD-Core open source 5G core on Kubernetes with Helm, including hardware requirements.

.. _deployment_5G_guide:

5G Deployment Guide
===================

Deployment Overview
-------------------

SD-Core is released with Helm charts and container images. We recommend using
**Kubernetes** and **Helm** to deploy SD-Core. All SD-Core container images are
hosted on Docker Hub and GitHub Registry.

Hardware Resource Requirements
------------------------------

SD-Core does not need a large machine. A typical deployment, such as the one
`Aether OnRamp <https://docs.aetherproject.org/onramp/overview.html>`_ installs, runs the whole 5G
core, a UPF and gNBSim on a single machine: OnRamp's Quick Start CI runs it on standard
GitHub-hosted Ubuntu runners (4 virtual CPUs and 16 GB of RAM).

What makes the chart defaults look large is the resource requests in the table below. They size
each pod for a production deployment under load, and Kubernetes reserves them whether the pod uses
them or not. A typical deployment turns them off, so the pods use only what they need. OnRamp's
values (``deps/5gc/roles/core/templates/sdcore-5g-values.yaml``):

- set ``resources.enabled: false`` in ``5g-control-plane`` and ``omec-sub-provision``;
- set ``resources.enabled`` in ``omec-user-plane`` (``bess-upf``) only when the UPF runs in DPDK
  mode, which needs dedicated CPU cores and hugepages;
- keep the chart's MongoDB defaults unless ``core.mongodb`` in ``vars/main.yml`` overrides them.
  Its Quick Start CI sets one MongoDB member and no arbiter, with ``mongod`` requesting 250m CPU
  and 256Mi of memory; do the same on a small machine.

``resources.enabled`` does not cover MongoDB or Kafka: the chart always applies
``5g-control-plane.mongodb.resources`` and ``5g-control-plane.kafka.resources``. With the defaults,
the three MongoDB pods alone request 6.3 CPU cores (3 x 2.1), more than a four-core machine has, so
on a small machine lower their requests as well. Do this only for a small deployment, such as a lab
or a test with a few subscribers: MongoDB needs its 2 CPU cores per pod to support 10K+ subscribers
(see `Resource Requests for Production`_). For example:

.. code-block:: yaml

   5g-control-plane:
     resources:
       enabled: false
     mongodb:
       resources:
         mongod:
           requests:
             cpu: 250m        # per pod; the limits (4 CPU, 2Gi) stay
             memory: 512Mi

   omec-sub-provision:
     resources:
       enabled: false

   omec-user-plane:   # the bess-upf chart in the umbrella chart
     resources:
       enabled: false

This leaves MongoDB requesting about 1 CPU core (3 x 0.35) in total. A few small UPF helper containers
(0.128 CPU each) and the hugepages, when enabled, keep their requests. When Kafka is enabled, lower
``5g-control-plane.kafka.resources`` the same way if needed.

Resource Requests for Production
""""""""""""""""""""""""""""""""

For a production deployment, or a test of the core under load, keep the requests on. The charts
apply them, with equal limits unless noted, by default (``resources.enabled: true`` in
``5g-control-plane``, ``omec-sub-provision`` and ``bess-upf``):

.. important::
   Keep the MongoDB request of 2 CPU cores per ``mongod`` pod for a deployment with 10K+
   subscribers. MongoDB is the control plane's shared database, and with less CPU it limits how many
   subscribers the core supports.

.. list-table:: CPU & Memory Requests for 5G components (chart defaults)
  :widths: 5 5 5
  :header-rows: 1

  * - SD-Core Component
    - Requested CPU
    - Requested Memory
  * - AMF
    - 2 CPU Cores
    - 1Gi
  * - SMF
    - 2 CPU Cores
    - 1Gi
  * - NRF
    - 2 CPU Cores
    - 1Gi
  * - NSSF
    - 2 CPU Cores
    - 1Gi
  * - AUSF
    - 2 CPU Cores
    - 1Gi
  * - PCF
    - 2 CPU Cores
    - 1Gi
  * - AF
    - 1 CPU Core
    - 1Gi
  * - UDR
    - 2 CPU Cores
    - 1Gi
  * - UDM
    - 2 CPU Cores
    - 1Gi
  * - WebUI (webconsole)
    - 1 CPU Core
    - 1Gi
  * - SimApp
    - 1 CPU Core
    - 1Gi
  * - UPF-Adapter
    - 1 CPU Core
    - 1Gi
  * - SCTP Load Balancer (optional, off by default)
    - 2 CPU Cores
    - 1Gi
  * - MetricFunc (optional, off by default)
    - 1 CPU Core
    - 1Gi
  * - Kafka (optional, off by default; per broker, 1 by default)
    - 0.25 CPU Cores (limit 1)
    - 512Mi (limit 1Gi)
  * - MongoDB (per pod; 2 data members and 1 arbiter by default)
    - 2 CPU Cores (``mongod``, limit 4) + 0.1 (agent)
    - 1Gi (``mongod``, limit 2Gi) + 256Mi (agent)
  * - UPF (``bess-upf``, per UPF pod)
    - 2 CPU Cores (``bessd``) + about 0.9 for the other containers
    - 2Gi (``bessd``) + about 450Mi for the other containers, plus 2 x 1Gi hugepages when enabled

.. note::
   SD-Core has been tested on the following Intel platforms:

   - Server: Intel Xeon processors, including Ice Lake, Granite Rapids and Granite Rapids-D
     (GNR-D).
   - Client: Intel Core Ultra processors, including Panther Lake.

Deployment Options
------------------

Development Environments
""""""""""""""""""""""""

For setting up a 5G development environment, please refer to
`Aether OnRamp <https://docs.aetherproject.org/onramp/overview.html>`_.

Production Environments - 5G
""""""""""""""""""""""""""""

To install SD-Core into your Kubernetes cluster, follow these steps:

Step 0: Install the Database Operators
''''''''''''''''''''''''''''''''''''''

The SD-Core Helm charts no longer bundle the Bitnami MongoDB and Kafka charts. MongoDB is deployed
through the `MongoDB Controllers for Kubernetes <https://github.com/mongodb/mongodb-kubernetes>`_
operator (enabled by default), and Kafka, when enabled, through the
`Strimzi Kafka Operator <https://strimzi.io>`_. Both operators and their CRDs are cluster
prerequisites that must be installed, watching the SD-Core namespace, before the SD-Core chart:

.. code-block:: bash

   # MongoDB operator (required unless an external MongoDB is used)
   helm repo add mongodb https://mongodb.github.io/helm-charts
   helm install mongodb-kubernetes mongodb/mongodb-kubernetes -n sdcore-5g --create-namespace \
     --set operator.watchNamespace=sdcore-5g

   # Strimzi Kafka operator (only if 5g-control-plane.kafka.enabled is true)
   helm repo add strimzi https://strimzi.io/charts/
   helm install strimzi-kafka-operator strimzi/strimzi-kafka-operator -n sdcore-5g

- MongoDB authentication is always on: set ``5g-control-plane.mongodb.password`` in your values file.
  The chart builds the network functions' MongoDB URL itself (Service ``<name>-svc``), and the
  configuration of AMF, NRF, PCF, SMF, UDR, UPF adapter and WebUI is rendered as Secrets instead
  of ConfigMaps.
- Every MongoDB member gets a persistent volume, so the cluster needs a default StorageClass.
- To use an external MongoDB instead, set ``5g-control-plane.mongodb.enabled: false`` and point
  ``5g-control-plane.config.mongodb.url`` and ``authUrl`` at it.
- MongoDB runs as a replica set of two data members and an arbiter by default
  (``5g-control-plane.mongodb.members`` and ``arbiters``), so it keeps a primary while a member moves.
- Kafka is disabled by default. When you enable it, two requirements apply:

  - The Strimzi operator must serve the ``kafka.strimzi.io/v1`` API. The chart declares its ``Kafka``
    and ``KafkaNodePool`` resources with that API version and no setting changes it, so an operator
    that does not serve it cannot be used.
  - The operator must support the Kafka version. The default, 4.3.2 (``5g-control-plane.kafka.version``),
    requires Strimzi 1.3.1 or later; with an operator that serves the ``v1`` API but not that Kafka
    version, set ``kafka.version`` to one it supports.

Step 1: Clone SD-Core 5G Helm Chart
''''''''''''''''''''''''''''''''''''

Clone the repository and update dependencies:

.. code-block:: bash

   git clone https://github.com/omec-project/sdcore-helm-charts.git
   cd sdcore-helm-charts/sdcore-helm-charts/
   helm dep update  # Update Helm dependencies

Step 2: Prepare Your Helm Values for 5G
''''''''''''''''''''''''''''''''''''''''

While you can modify the existing ``values.yaml`` directly, we recommend creating a
separate values file (e.g., ``myvalues.yaml``) using ``values.yaml`` as a template.
This approach makes it easier to track your customizations and upgrade in the future.

For detailed explanations of the supported Helm values, refer to the Configuration
section below.

Step 3: Install 5G Using SD-Core Umbrella Helm Chart
'''''''''''''''''''''''''''''''''''''''''''''''''''''

The following command deploys the SD-Core Helm chart with release name ``sdcore-5g``
in the ``sdcore-5g`` namespace:

.. code-block:: bash

   helm install -n sdcore-5g --create-namespace -f myvalues.yaml sdcore-5g .

.. note::
   Adjust the chart path (``.``, the ``sdcore-helm-charts`` umbrella chart directory) to match your
   local directory structure where you cloned the sdcore-helm-charts repository.

**Verify the Installation**

Check the Helm release status:

.. code-block:: bash

    helm -n sdcore-5g ls
    kubectl get pods -n sdcore-5g

Example output of ``kubectl get pods`` with the default values (the MongoDB operator installed in
Step 0 runs in the same namespace; pod name suffixes and ages will differ):

.. code-block:: text

    NAME                                READY   STATUS    RESTARTS   AGE
    af-794f6bc999-8z9td                 1/1     Running   0          10m
    amf-5d84ccb587-x8b2r                1/1     Running   0          10m
    ausf-57c665bd98-r9t9x               1/1     Running   0          10m
    mongodb-0                           2/2     Running   0          10m
    mongodb-1                           2/2     Running   0          9m
    mongodb-arb-0                       2/2     Running   0          10m
    mongodb-kubernetes-operator-...     1/1     Running   0          12m
    nrf-5b76f8cbdc-fb8ws                1/1     Running   0          10m
    nssf-749598c758-lwkzm               1/1     Running   0          10m
    pcf-6c77f966d5-j86p9                1/1     Running   0          10m
    simapp-6549f79d79-rh6dq             1/1     Running   0          10m
    smf-5f7bcc456b-95567                1/1     Running   0          10m
    udm-5bc879dc6c-4dqhf                1/1     Running   0          10m
    udr-59f87695b4-sbs4s                1/1     Running   0          10m
    upf-0                               5/5     Running   0          10m
    upf-adapter-7d9f8b6c5-k2x7p         1/1     Running   0          10m
    webui-76c549747b-6xv2r              1/1     Running   0          10m

With ``kafka.enabled``, ``config.metricfunc.deploy`` or ``config.sctplb.deploy`` set, the Kafka, MetricFunc
and SCTP load balancer pods appear as well.

**Application Function (AF)**

The ``5g-control-plane`` chart deploys the AF by default (``config.af.deploy: true``). The AF registers at
the NRF, discovers the PCF through it (set ``pcfUri`` in ``config.af.cfgFiles`` to skip discovery) and
exposes a northbound HTTP API on port ``7782`` (Service ``af``, set by ``config.af.northbound.port``) for
the IMS P-CSCF. Set ``config.af.deploy: false`` if no IMS is used. The northbound API is unauthenticated
unless ``northbound.authTokenFile`` is set in ``afcfg.yaml``, so restrict access to it to the IMS network.

**Uninstall SD-Core**

To uninstall the SD-Core deployment:

.. code-block:: bash

   helm -n sdcore-5g uninstall sdcore-5g
   kubectl delete namespace sdcore-5g  # Optional: remove the namespace

Cloud Native Configuration - 5G
""""""""""""""""""""""""""""""""

Following configuration need to be enabled in 5G helm values override file.
It is important to understand usage of following flags

- **SCTP Load Balancer** :
  Enable this flag to introduce SCTP Load Balancer between gNBs and multiple AMF instances
  to load balance sctp connections across multiple AMF instances.

- **DB Store** :
  Enable this flag to preserve AMF context or SMF PDU session into Database.
  This is required for any AMF/SMF instance to load session/context of any
  other instance which being fault recovered.
  With it, the SMF (4.3.7 or later) also keeps the UE addresses of stored sessions reserved after a
  restart, so it does not give them to other UEs.

- **UPF-Adapter** :
  Deployed by default between the SMF instances and the UPF. It is required when the UPF does not
  support multiple SMF associations with the same PFCP node ID; disable it if it is not needed.

- **NRF Keep-Alive** :
  Enable this flag for NRF to maintain multiple NF profiles and trigger periodic
  profile updates from the registered NFs.

- **UE IP-Address alloc via UPF** :
  Enable this config to get UE IP-Address allocated via UPF rather than locally by SMF.

- **Static UE IP-Address alloc** :
  Enable this config to reserve static UE IP-Address for any specific UE.

- **NRF access token signing key** :
  Provide a deployment-specific key that the NRF uses to sign OAuth2 access tokens.

- **Non-root user** :
  The network functions run as a non-root user by default; the user can be changed.

- **Core dumps** :
  Enable this config to collect core dumps of crashing network functions on the node.

- **Custom IMSI support** :
  Employ this config to have custom IMSI(starts with leading zeroes) for development environment with real UE.

- **AMF N2 source addresses** :
  Keep each gNB's own address on N2 instead of the node address (``externalTrafficPolicy``).

- **AMF health check** :
  Restart an AMF that has lost all its NGAP associations (``healthz``).

Enable AMF Sctp Load Balancer
'''''''''''''''''''''''''''''
Edit sd-core-5g-values.yaml as following

.. code-block:: yaml

   5g-control-plane:
     config:
       sctplb:
         deploy: true

Keep gNB Addresses on N2 (AMF ``externalTrafficPolicy``)
'''''''''''''''''''''''''''''''''''''''''''''''''''''''''
With the default (``Cluster``) traffic policy, ``kube-proxy`` masquerades every SCTP association that
arrives on the AMF's ``externalIp``, so the AMF's logs, its ``gnb_session_profile`` metric and its
traces show every gNB as one node address. Set the policy to ``Local`` to keep each gNB's address:

.. code-block:: yaml

   5g-control-plane:
     config:
       amf:
         ngapp:
           externalIp: <IP-address-for-N2-interface>
           externalTrafficPolicy: Local

- ``Local`` delivers traffic only to AMF pods on the node that owns ``externalIp``, so the AMF must run
  on that node (for example, with ``nodeSelectors``).
- On a ``ClusterIP`` Service the field needs Kubernetes 1.29 or later; older API servers reject it.

Enable the AMF Health Check
'''''''''''''''''''''''''''
``config.amf.healthz.enabled: true`` points the AMF's liveness probe at its ``/healthz`` endpoint instead
of its SBI port (it needs AMF rel-3.3.2 or later). The AMF is then restarted when it has held an NGAP
association and holds none, a state a TCP probe cannot see.

.. code-block:: yaml

   5g-control-plane:
     config:
       amf:
         healthz:
           enabled: true

- An AMF that has never held an association reports healthy, so a fresh deployment whose gNBs have not
  connected yet is not restarted.
- When every gNB goes away (a planned RAN restart or a transport outage), the AMF is restarted too, about
  30 seconds later with the default probe settings, and state it holds only in memory is lost.
- It has no effect with ``config.sctplb.deploy: true``, because the gNBs then associate with the SCTP
  load balancer and the AMF holds no association of its own.

Enable AMF DB Store
'''''''''''''''''''
Edit sd-core-5g-values.yaml as following

.. code-block:: yaml

   5g-control-plane:
     config:
       amf:
         cfgFiles:
           amfcfg.yaml:
             configuration:
               enableDBStore: true

Enable SMF DB Store
'''''''''''''''''''
Edit sd-core-5g-values.yaml as following

.. code-block:: yaml

   5g-control-plane:
     config:
       smf:
         cfgFiles:
           smfcfg.yaml:
             configuration:
               enableDBStore: true

UPF-Adapter
'''''''''''
The UPF-Adapter is deployed by default (``config.upfadapter.deploy: true``). To run without it, edit
sd-core-5g-values.yaml as following

.. code-block:: yaml

   5g-control-plane:
     config:
       upfadapter:
         deploy: false

Enable NRF Keep-Alive
''''''''''''''''''''''
Edit sd-core-5g-values.yaml as following

.. code-block:: yaml

   5g-control-plane:
     config:
       nrf:
         cfgFiles:
           nrfcfg.yaml:
             configuration:
               mongoDBStreamEnable: false
               nfProfileExpiryEnable: true
               nfKeepAliveTime: 60

Enable UE IP-Address allocation by UPF
''''''''''''''''''''''''''''''''''''''
This is optional feature to allocate UE IP-Address via UPF rather than locally via SMF.
The UPF keeps one address pool per DNN and picks it by the Network Instance the SMF sends.
Edit sd-core-5g-values.yaml as following

.. code-block:: yaml

   omec-user-plane:
     config:
       upf:
         cfgFiles:
           upf.jsonc:
             cpiface:
               dnn: "internet"
               hostname: "upf"
               enable_ue_ip_alloc: true
               ue_ip_pools:
                 - dnn: "internet"
                   pool: "192.168.0.0/24"

The single ``ue_ip_pool`` setting is deprecated. See :doc:`../configuration/config_upf` for the
pool selection rules.

Configure the NRF Access Token Signing Key
''''''''''''''''''''''''''''''''''''''''''
The NRF signs OAuth2 access tokens (``/oauth2/token``) with a PEM private key (PKCS#8, PKCS#1 RSA
or SEC1 EC): RSA of at least 2048 bits, ECDSA P-256/P-384/P-521, or Ed25519. Provision a
deployment-specific key (for example, as a mounted Secret) and reference it as follows

.. code-block:: yaml

   5g-control-plane:
     config:
       nrf:
         cfgFiles:
           nrfcfg.yaml:
             configuration:
               accessTokenKey: /path/to/nrf-token.key

The ``5g-control-plane`` chart does not mount extra files into the NRF pod, so the key file has
to be added to the pod (for example, with a post-render patch that mounts a Secret).
If ``accessTokenKey`` is not set, the SBI TLS key (``sbi.tls.key``) is used; with the chart
defaults, that is the NRF's chart-issued TLS key (``/var/run/certs/tls.key``). If no key can be loaded,
the NRF still starts and serves discovery and management, but access token requests fail with
HTTP 500. A configured ``accessTokenKey`` that cannot be loaded aborts NRF startup. The ``kid``
header of a token is the ``base64url`` SHA-256 of the PKIX-encoded public key.

Run the Network Functions as a Non-Root User
''''''''''''''''''''''''''''''''''''''''''''
The control-plane network functions run as UID/GID 1000 (``podSecurityContext`` in the
``5g-control-plane`` chart). Set ``5g-control-plane.podSecurityContext`` to other IDs to change the
user, or to ``null`` to drop the pod security context and run them as the user set in each
image (UID 1000 for the SD-Core images).

Enable Core Dumps
'''''''''''''''''
With core dumps enabled, every control-plane pod gets a privileged init container, running as
root, that sets the node's ``kernel.core_pattern`` to write cores to ``/tmp/coredump`` and gives
the pod user that directory. The network functions themselves keep running as the non-root pod
user. Cores land in ``5g-control-plane.config.coreDump.path`` on the node, which is created if missing.

.. code-block:: yaml

   5g-control-plane:
     config:
       coreDump:
         enabled: true
         path: /tmp/coredump

.. note::
   ``kernel.core_pattern`` is a node-wide setting: it applies to every process on the node, not
   only to SD-Core.

Enable Static UE IP-Address allocation
''''''''''''''''''''''''''''''''''''''
This config shall help in reserving Static UE IP-Address for any given UE.
The config should mention details about DNN, UE's IMSI and preferred IP-Address from that DNN pool.

.. code-block:: yaml

   5g-control-plane:
     config:
       smf:
         cfgFiles:
           smfcfg.yaml:
             configuration:
               staticIpInfo:
               - dnn: internet
                 imsiIpInfo:
                   supi-123456789012341: "172.250.237.10"
                   supi-123456789012342: "172.250.237.11"

With the SMF DB store enabled, a stored session of another subscriber may still have an address that
was just made static. The SMF (4.3.7 or later) then refuses the static subscriber's session until the
other one is released.

Other Chart Options
'''''''''''''''''''
The ``5g-control-plane`` chart has more settings, described in the comments of its ``values.yaml``:

- ``probes.startup``, ``probes.liveness`` and ``probes.readiness``: the TCP probes of the network
  functions (on by default); every field besides ``enabled`` is passed to the probe as it is.
- ``config.certs``: the chart-managed certificates for SBI TLS: ``clusterDomain``, ``leafValidityDays``
  and ``sharedCA.existingPrivateSecret`` to reuse an existing CA instead of a chart-managed one.
- ``mongodb.version``, ``mongodb.user``, ``mongodb.members`` and ``mongodb.arbiters``: the MongoDB
  version, the user the network functions connect as, and the replica set size.
- ``nodeSelectors``: pin the control plane to labeled nodes (off by default).

Enable Custom IMSI with real UE 5G deployment
'''''''''''''''''''''''''''''''''''''''''''''

To use test SIMs with another PLMN, for example MCC/MNC 001/22 instead of the default 208/93,
override the subscribers, the device group IMSIs and the slice PLMN that simapp provisions. They are
in the ``omec-sub-provision`` chart values, under
``config.simapp.cfgFiles."simapp.yaml".configuration``.

.. code-block:: yaml

   omec-sub-provision:
     config:
       simapp:
         cfgFiles:
           simapp.yaml:
             configuration:
               subscribers:
               - ueId-start: "001220100007487"
                 ueId-end: "001220100007500"
                 plmnId: "00122"
                 opc: "981d464c7c52eb6e5036234984ad0bcf"
                 op: ""
                 key: "5122250214c33e723a5dd523fc145fc0"
                 sequenceNumber: "16f3b3f70fc2"
               device-groups:
               - name: "gnbsim-user-group1"
                 imsis:
                   - "001220100007487"
                 # ... ip-domains and the other device group fields, as in the chart's values.yaml
               network-slices:
               - name: "slice1"
                 # ... slice-id, site-device-group and application-filtering-rules as in values.yaml
                 site-info:
                   plmn:
                     mcc: "001"
                     mnc: "22"
                   # ... gNodeBs, site-name and upf as in values.yaml

- Helm replaces lists as a whole, so copy the complete ``subscribers``, ``device-groups`` and
  ``network-slices`` entries from the chart's ``values.yaml`` and change only the IMSIs and the PLMN.
- The ``key`` and ``opc`` values must match the ones programmed in the SIMs.
- The IMSIs in a device group must belong to the PLMN of the slices that use it.
