..
   SPDX-FileCopyrightText: © 2020 Open Networking Foundation <support@opennetworking.org>
   SPDX-License-Identifier: Apache-2.0

.. meta::
   :description: 3GPP Release 18 procedures, interfaces and features supported by the Aether SD-Core open source 5G core.

.. _5g-compliance:

3GPP Release 18 support (5G)
============================

SD-Core's 5G core is built on the 3GPP Release 18 versions of its protocol specifications:

- NGAP (``ngap`` module): generated from the TS 38.413 V18.1.0 ``ASN.1`` definitions (``38413-i10``).
- NAS (``nas`` module): TS 24.501 Release 18; its cause values are checked against V18.13.0.
- Service Based Interface APIs (``openapi`` module): generated from the Release 18 OpenAPI
  definitions, for example TS 29.510 V18.6.0 (NRF), TS 29.518 V18.5.0 (AMF), TS 29.502 V18.6.0
  (SMF) and TS 29.512 V18.5.0 (PCF).

Messages and information elements follow those versions. This is not a conformance
certification: SD-Core supports the subset of Release 18 procedures and services listed on this
page, and features listed as not supported are not implemented.

High Level Summary
------------------

* Service based Interfaces supported
    * Nnssf, Nnrf, Npcf, Nudm, Nudr, Nausf, Namf, Nsmf


.. image:: ../_static/images/5G_Interfaces.png
  :width: 700px


* Reference model based Interfaces supported
    * N1, N2, N3, N4, N5, N6, N7, N8, N9, N10, N11, N12, N13, N15, N22, N35, N36

.. image:: ../_static/images/5G_Arch_ reference_model.png
  :width: 700px

* Unified Data Repository (UDR) Interfaces supported
    * N35, N36

* NF supported
    * AMF, NRF, SMF, PCF, UDM, UDR, NSSF, AUSF, N3IWF, AF

* NF not supported
    * NEF, NWDAF, CHF, UDSF

* High Level Features supported
    * UE Registration
    * UE De-Registration
    * PDU Session Establishment/Modification/Release
    * AN Release
    * Network triggered Service Request
    * Xn based inter NG-RAN handover
    * Intra-AMF N2 based inter NG-RAN handover
    * UPF usage reporting (PFCP URR with periodic, volume and time thresholds; TS 29.244)
    * Per-DNN UE IP address pools in the UPF, selected by Network Instance

* High Level Features Not supported
    * Charging Interfaces
    * Lawful Intercept (from UPF 2.7.0 the UPF can act as the point of interception for
      content, but the SMF side, which tasks it, is not released yet)
    * URLLC (Ultra-Reliable Low Latency Communication)
    * Location Based Services
    * Inter-AMF N2 based handover (requires N14)
    * TSN ( Time Sensitive Networking)


SMF Compliance
--------------

* Specifications
   * 23.501
   * 23.502
   * 29.502
   * 29.244 (PFCP)
   * 23.527 - Restoration

* Interfaces
    * SBI : Yes
    * N4(UPF), N7(PCF), N10(UDM), N11(AMF) : Yes
    * N16(SMF) : No

* Services
    * PDU Session Management
    * Event Exposure
    * NIDD

* Service Operations
    * PDU Session Management
        * SM contexts collection
            * Create SM Context : Yes
        * Individual SM context
            * Retrieve SM Context : No
            * Update SM Context : Yes
            * Release SM Context : Yes
            * Notify SM Context Status : Yes
            * Send MO Data : No
        * PDU sessions collection
            * Create : No
        * Individual PDU session
            * Update : No
            * Release : No
            * Notify Status : No
            * Retrieve : No
            * Send MO Data: No
            * Transfer MO Data : No
            * Transfer MT Data : No
    * Event Exposure
        * No
    * NIDD
        * No

* Not supported Features
    * Charging interface
    * 5G VN Group communication

AMF Compliance
--------------
* Specification References
    * 23.501
    * 23.502
    * 29.518 (AMF Services)
    * 29.507 (AMF to PCF interface)

* Interfaces
    * SBI : Yes
    * N11(SMF), N15(PCF), N8(UDM), N12(AUSF), N22(NSSF), N2(AN/NGAP), N1(UE/NAS) : Yes
    * N14(AMF), N58(NSSAAF) : No

* Services
    * Communication
    * Event Exposure
    * Mobile Terminated
    * Location

* Service Operations
    * Communication
        * UE Context Transfer : Yes
        * Registration Status Update : Yes
        * N1N2 Message Transfer (UE Specific) : Yes
        * N1N2 Transfer Failure Notification (UE Specific) : Yes
        * N1N2 Message Subscribe (UE Specific) : Yes
        * N1N2 Message Unsubscribe (UE Specific) : Yes
        * N1 Message Notify (UE Specific) : Yes
        * N2 Info Notify (UE Specific) : No
        * Non Ue N2 Message Transfer : No
        * Non Ue N2 Info Subscribe : No
        * Non Ue N2 Info Unsubscribe : No
        * N2 Info Notify : No
        * EBI Assignment : Yes
        * Create UE Context : Yes
        * Release UE Context : Yes
        * Relocate UE Context : No
        * Cancel Relocate UE Context : No
        * AMF Status Change Subscribe : Yes
        * AMF Status Change Unsubscribe : Yes
        * AMF Status Change Notify : Yes
    * Event Exposure
        * Subscribe : Yes
        * Unsubscribe : Yes
        * Notify : No (reports are returned only in the subscribe response)
    * Mobile Terminated
        * Enable UE Reachability : No
        * Provide Domain Selection Info : Yes
    * Location
        * Provide Positioning Info : No
        * Event Notify : No
        * Provide Location Info : Yes
        * Cancel Location : No

* Consumer Service Operations
    * PCF
        * AM Policy Control Create : Yes
        * AM Policy Control Delete : Yes
        * AM Policy Control Update : Yes
    * NRF
        *  NF Registration : Yes
        *  NF De-Registration : Yes
        *  NF Selection : Yes
    * SMF
        * Create SM Context : Yes
        * Update SM Context : Yes
        * Release SM Context : Yes
    * AUSF
        * UE Authentication Auth Request : Yes
        * 5G AKA Confirm Request : Yes
        * EAP Auth Confirm Request : Yes
    * UDM
        * UE CM Registration : Yes
        * SDM Subscribe : Yes
        * Get UE Context In SMF Data : Yes
        * Get SMF Selection Data : Yes
        * Get AM Data : Yes
        * Get SliceSelection Data : Yes
        * SDM Info (UPU Ack) : Yes (the UDM does not implement it yet)
    * NSSF
        * Selection Data For Registration : Yes

.. note::
    Interface to EIR not supported. Interface between AMF/AMF not supported. 4G to 5G handover not supported.

NRF Compliance
--------------

* Specifications
   * 29.510

* Interfaces
    * SBI : Yes
    * N27(NRF) : No

* Services
    * NF Management
    * NF Discovery
    * Access Token
    * Bootstrapping

* Service Operations
    * NF Management
        * NF Register : Yes
        * NF Update : Yes
        * NF Deregister : Yes
        * NF Status Subscribe : Yes
        * NF Status Notify : Yes
        * NF Status Unsubscribe : Yes
        * NF List Retrieval : Yes (TS 29.510 UriList, with paging)
        * NF Profile Retrieval : Yes
    * NF Discovery
        * NF Discover : Yes
    * Access Token
        * Access Token Request : Yes
    * Bootstrapping
        * Bootstrapping Get : No


AUSF Compliance
---------------

* Specifications
   * 33.501
   * 29.509

* Interfaces
    * SBI : Yes
    * N12(AMF), N13(UDM) : Yes

* Services
    * UE Authentication
    * SoR Protection
    * UPU Protection

* Service Operations
    * UE Authentication
        * Authenticate : Yes
        * Deregister : Yes
        * Delete 5G AKA / EAP Authentication Result : Yes
    * SoR Protection
        * Protect : No
    * UPU Protection
        * Protect : No



UDR Compliance
--------------
* Interfaces
    * SBI : Yes
    * N35(UDM), N36(PCF) : Yes
    * N37(NEF) : No

* Services
    * Data Repository
    * Group IDmap

* Service Operations
    * Subscription Data Repository
        * Query : Yes
        * Create : Yes
        * Delete : Yes
        * Update : Yes
        * Subscribe : Yes
        * Unsubscribe : Yes
        * Notify : Yes
    * Policy Data Repository
        * Query : Yes (AM policy data, SM policy data and BDT data)
        * Create : No
        * Delete : No
        * Update : No
        * Subscribe : No
        * Unsubscribe : No
        * Notify : No
    * Exposure Data Repository
        * Query : No
        * Create : No
        * Delete : No
        * Update : No
        * Subscribe : No
        * Unsubscribe : No
        * Notify : No
    * Application Data Repository
        * Query : No
        * Create : No
        * Delete : No
        * Update : No
        * Subscribe : No
        * Unsubscribe : No
        * Notify : No
    * Group IDmap
        * Query : No


UDM Compliance
--------------

* Specification
    * 29.503 - 5G System; Unified Data Management Services; Stage 3


* Interfaces
    * SBI : Yes
    * N8(AMF), N10(SMF), N13(AUSF), N60(PCF): Yes
    * N59(NSSAAF) : No
    * N21 (SMSF) : No

* Services
    * Subscriber Data Management
    * UE Context Management
    * UE Authentication
    * Event Exposure
    * Parameter Provision
    * NIDD Authorization
    * MT

* Service Operations
    * Subscriber Data Management
        * Get : Yes
        * Subscribe : Yes
        * ModifySubscription : Yes
        * Unsubscribe : Yes
        * Notification : Yes
        * Info : No
    * UE Context Management
        * Registration : Yes
        * DeregistrationNotification : Yes
        * Deregistration : Yes
        * Get : Yes
        * Update : Yes
        * P-CSCF Restoration Notification : No
        * P-CSCF Restoration Trigger : No
        * AMF Deregistration : No
        * PEI Update : No
    * UE Authentication
        * Get : Yes
        * GetHssAv : No
        * Result Confirmation : Yes
    * Event Exposure
        * Subscribe : Yes
        * Unsubscribe : Yes
        * Notify : No
        * Modify Subscription : Yes
    * Parameter Provision
        * Update : Yes
        * Create : No
        * Delete : No
        * Get : No
    * NIDD Authorization
        * Get : No
        * Notification : No
    * MT
        * Provide Ue Info : No
        * Provide Location Info : No



NSSF Compliance
---------------

* Specifications
   * 29.531

* Interfaces
    * SBI : Yes
    * N22(AMF) : Yes
    * N31(NSSF): No

* Services
    * NS Selection
    * NSSAI Availability

* Service Operations
    * NS Selection
        * Get : Yes
    * NSSAI Availability
        * Update : Yes
        * Subscribe : Yes
        * Unsubscribe : Yes
        * Notify : No
        * Delete : Yes
        * Options : No


PCF Compliance
--------------

* Specifications
   * 23.501
   * 23.502
   * 23.503
   * 29.507
   * 29.512
   * 29.513
   * 29.514

* Interfaces
    * SBI : Yes
    * N7(SMF), N15(AMF), N60(UDM), N36(UDR), N5(AF) : Yes

* Services
    * AM Policy Control : Yes
    * SM Policy Control : Yes
    * Policy Authorization : Yes
    * BDT Policy Control : Yes
    * UE Policy Control : No

* Service Operations
    * SM Policy
        * SM Policy Control Create : Yes
        * SM Policy Control Get : Yes
        * SM Policy Control Update : Yes
        * SM Policy Control Update Notify : Yes
        * SM Policy Control Delete : Yes
    * AM Policy
        *  AM Policy Control Create : Yes
        *  AM Policy Control Get : Yes
        *  AM Policy Control Update : Yes
        *  AM Policy Control Update Notify : No
        *  AM Policy Control Delete : Yes
    * Policy Authorization (N5)
        * App Session Create : Yes
        * App Session Get : Yes
        * App Session Modify : Yes
        * App Session Delete : Yes
        * Events Subscription Update : Yes
        * Events Subscription Delete : Yes
        * P-CSCF Restoration : No
    * BDT Policy Control
        * Create : Yes
        * Get : Yes
        * Update : Yes
    * UE Policy Control
        * Create, Get, Update, Delete : No


N3IWF Compliance
----------------

The Non-3GPP Interworking Function lets UEs reach the 5G core over untrusted non-3GPP access,
such as WiFi. The UE builds an IPsec tunnel to the N3IWF, which relays its NAS signaling to the
AMF over N2 and its user traffic to the UPF over N3. The AMF keeps separate registration state
for 3GPP and non-3GPP access. The N3IWF is not deployed by the SD-Core Helm charts; it runs as
a standalone binary or container.

* Specifications
   * 23.501
   * 23.502
   * 38.413 (NGAP)

* Interfaces
    * N2(AMF), N3(UPF) : Yes
    * NWu(UE): IKEv2 and IPsec, with NAS over TCP : Yes

AF Compliance
-------------

The Application Function is the N5 consumer of the IMS: the P-CSCF asks it for QoS on a call and it
creates, updates and deletes the application session at the PCF.

* Specifications
   * 29.514
   * 29.510

* Interfaces
    * SBI : Yes
    * N5(PCF) : Yes
    * Northbound (P-CSCF) : HTTP, port 7782

* Services
    * Npcf_PolicyAuthorization consumer : Yes
    * Naf_EventExposure producer : No
    * Nnrf_NFManagement (register, heartbeat, deregister) : Yes
    * Nnrf_NFDiscovery (PCF discovery) : Yes

* Service Operations
    * App Session Create : Yes
    * App Session Update : Yes
    * App Session Delete : Yes
    * Notify : Yes (logged only)
    * Terminate : Yes
