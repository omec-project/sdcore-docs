..
   SPDX-FileCopyrightText: © 2020 Open Networking Foundation <support@opennetworking.org>
   SPDX-License-Identifier: Apache-2.0

.. _deployment_4G_guide:

4G Deployment Guide
====================

.. warning::
   SD-Core 4G is deprecated. It is still packaged in the Helm charts, but it is no
   longer developed or maintained, and it will be removed in a future release. Use the
   5G core for new deployments.

Deployment Overview
-------------------

SD-Core is released with Helm charts and container images. We recommend using
**Kubernetes** and **Helm** to deploy SD-Core. All SD-Core container images are
hosted on Docker Hub.

Hardware Resource Requirements
------------------------------

.. list-table:: CPU & Memory Requirements for 4G components
  :widths: 5 5 5
  :header-rows: 1

  * - SD-Core Component
    - Required CPU
    - Required Memory in Gi
  * - MME
    - 2 CPU Cores
    - 2Gi
  * - SPGW
    - 2 CPU Cores
    - 5Gi
  * - PCRF
    - 2 CPU Cores
    - 1Gi
  * - HSS
    - 2 CPU Cores
    - 1Gi
  * - Config4G
    - 1 CPU Cores
    - 1Gi
  * - SimApp
    - 1 CPU Cores
    - 1Gi
  * - Cassandra
    - 2 CPU Cores
    - 4Gi

.. note::
   SD-Core has been tested on the following Intel platforms:

   - Server: Intel Xeon processors, including Ice Lake, Granite Rapids and Granite Rapids-D
     (GNR-D).
   - Client: Intel Core Ultra processors, including Panther Lake.

Deployment Options
------------------

Development Environments
""""""""""""""""""""""""

For setting up a 4G development environment, please refer to
`Aether OnRamp <https://docs.aetherproject.org/onramp/overview.html>`_.

Production Environments - 4G
""""""""""""""""""""""""""""

To install SD-Core into your Kubernetes cluster, follow these steps:

Step 1: Clone SD-Core 4G Helm Chart
''''''''''''''''''''''''''''''''''''

Clone the repository and update dependencies:

.. code-block:: bash

   git clone https://github.com/omec-project/sdcore-helm-charts.git
   cd sdcore-helm-charts/sdcore-helm-charts/
   helm dep update  # Update Helm dependencies

Step 2: Prepare Your Helm Values for 4G
''''''''''''''''''''''''''''''''''''''''

While you can modify the existing ``values.yaml`` directly, we recommend creating a
separate values file (e.g., ``myvalues.yaml``) using ``values.yaml`` as a template.
This approach makes it easier to track your customizations and upgrade in the future.

The umbrella chart installs the 5G control plane by default (``5g-control-plane.enable5G: true``)
and leaves the 4G control plane off (``omec-control-plane.enable4G: false``). To install 4G, set
at least the following in your values file:

.. code-block:: yaml

   omec-control-plane:
     enable4G: true

   5g-control-plane:
     enable5G: false

   omec-sub-provision:
     images:
       tags:
         simapp: simapp:rel-1.7.0   # the last Simapp that writes the 4G device-group format
     config:
       simapp:
         cfgFiles:
           simapp.yaml:
             configuration:
               provision-network-slice: true   # Simapp 1.7.0 skips groups and slices otherwise
               sub-provision-endpt:
                 addr: config4g   # the 4G WebUI Service; the default, webui, is the 5G one
                 port: 5000
               device-groups:
               - name: "gnbsim-user-group1"   # the group the chart's default slice uses
                 imsis:
                   - "208930100007500"   # list each subscriber IMSI of the group
                 ip-domain-name: "pool1"
                 ip-domain-expanded:   # one IP domain, not the 5G ip-domains list
                   dnn: internet
                   dns-primary: "8.8.8.8"
                   mtu: 1460
                   ue-ip-pool: "192.168.100.0/24"
                   ue-dnn-qos:
                     dnn-mbr-downlink: 5
                     dnn-mbr-uplink: 2
                     bitrate-unit: Mbps
                     traffic-class:
                       name: "gold"
                       qci: 9
                       arp: 6
                       pdb: 300
                       pelr: 6
                 site-info: "enterprise"

Simapp (``omec-sub-provision``, on by default) provisions the subscribers, device groups and
network slices in its configuration through the WebUI's REST API. Changing its endpoint alone is
not enough for 4G:

- Its default endpoint is the 5G WebUI Service ``webui``, which does not exist when ``enable5G`` is
  false, so point it at the 4G WebUI Service ``config4g``.
- The 4G WebUI image (``omec-control-plane.images.tags.config4g``) dates from 2022 and reads one
  ``ip-domain-expanded`` per device group. Simapp 1.7.1 and later, which the chart deploys, send
  an ``ip-domains`` list instead, so the 4G WebUI would get no DNN, UE IP pool or QoS for the
  group. Simapp 1.7.0 is the last release that sends ``ip-domain-expanded``, and it provisions
  device groups and network slices only with ``provision-network-slice: true``.
- Write every device group with ``ip-domain-expanded``. Helm replaces the chart's default
  ``device-groups`` list with yours, and keeps the default subscribers and network slice
  (``slice1``, which uses ``gnbsim-user-group1``) unless you set those lists too (see
  :doc:`../configuration/config_simapp`). Settings that Simapp 1.7.0 does not know, such as
  ``max-workers``, are ignored.
- Simapp 1.7.0 does not apply changes to its ConfigMap while it runs with Helm charts 2.0.0 or
  later, 6.1.9 included. Restart its pod to send the configuration again.

This combination of the 4G charts and Simapp 1.7.0 is not tested in CI; 4G is deprecated and
unmaintained.

For detailed explanations of the supported Helm values, refer to the Configuration
section below.

Step 3: Install 4G Using SD-Core Umbrella Helm Chart
'''''''''''''''''''''''''''''''''''''''''''''''''''''

The following command deploys the SD-Core Helm chart with release name ``sdcore-4g``
in the ``sdcore-4g`` namespace:

.. code-block:: bash

   helm install -n sdcore-4g --create-namespace -f myvalues.yaml sdcore-4g .

.. note::
   Adjust the chart path (``.``, the ``sdcore-helm-charts`` umbrella chart directory) to match your
   local directory structure where you cloned the sdcore-helm-charts repository.

**Verify the Installation**

Check the Helm release status:

.. code-block:: bash

   helm -n sdcore-4g ls

**Uninstall SD-Core**

To uninstall the SD-Core deployment:

.. code-block:: bash

   helm -n sdcore-4g uninstall sdcore-4g
   kubectl delete namespace sdcore-4g  # Optional: remove the namespace
