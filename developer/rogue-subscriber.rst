..
   SPDX-FileCopyrightText: 2023-present Intel Corporation
   SPDX-FileCopyrightText: © 2020 Open Networking Foundation <support@opennetworking.org>
   SPDX-License-Identifier: Apache-2.0

.. _rogue-subscriber:

Dynamic Subscription revoking provision
=======================================

This feature enables 5G network to revoke subscription of specific UE.
It is required that user identifies the IP-Address of specific UE to be disabled.
The custom user application can make available the IP-Address of specific UE to 5G
core network via Metric-Function API. The 5G network shall revoke the specific UE's
subscription based on UE IP-Addresses received.

Following diagram show one such use case of identifying malicious UE and then revoking its subscription from 5G core.

.. image:: ../_static/images/rogue-subscriber.png
  :width: 500px

* The UPF shall detect malicious UE IP-Address and the user application shall learn it.
* The user application shall maintain the malicious subscriber's IP Address.
* The Controller functionality of the MetricFunction shall keep polling the user application to fetch malicious
  subscriber's IP
  Address.
* The metricfunc manages all subscriber contexts, so the Controller identifies the IMSI associated to malicious
  Subscriber IP.
* The MetricFunc Pod notifies the ROC to disable the SIM Card associated with malicious subscriber.
* ROC updates the Config Server(webui) with updated Device Group(s) and slice(s) information.
* AMF initiates a network-triggered deregistration procedure to detach the UE from the 5G core.

The Metric-Function configuration to poll the user application. MetricFunc is off by default in
the ``5g-control-plane`` chart (``config.metricfunc.deploy: false``). Its configuration file is the
``metricscfg.yaml`` entry of ``config.metricfunc.cfgFiles``; ``metricscfg.yaml`` is a literal key,
so set it as a nested map in a values file rather than as a dotted ``--set`` path.

MetricFunc learns each subscriber's IP address from the events SMF and AMF publish to Kafka, so
Kafka must be enabled too (``kafka.enabled``, off by default). Without it the controller cannot
map a rogue IP address to an IMSI and skips that address, so nothing is revoked. Enabling Kafka
requires the Strimzi Kafka operator in the cluster; see
:ref:`Step 0 of the 5G deployment guide <deployment/deployment5G:Step 0: Install the Database Operators>`
for the operator and its version requirements. A values file that turns on both:

.. code-block:: yaml

   5g-control-plane:
     kafka:
       enabled: true                 # SMF and AMF publish subscriber events; needs Strimzi
     config:
       metricfunc:
         deploy: true
         cfgFiles:
           metricscfg.yaml:
             configuration:
               controllerFlag: true          # run the controller (default false)
               userAppApiServer:
                 addr: "userapp.omec.svc"
                 port: 9301
                 path: ""                    # optional path appended to http://<addr>:<port>
                 pollInterval: 30            # seconds between polls (default 30)
               rocEndPoint:
                 addr: "roc-aether-roc-gui-v2-1-external.aether-roc.svc"
                 port: 80

Helm merges these maps with the chart's defaults, so the default Kafka ``nfStreams`` stay in place.
