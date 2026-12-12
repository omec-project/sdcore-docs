..
   SPDX-FileCopyrightText: © 2020 Open Networking Foundation <support@opennetworking.org>
   SPDX-License-Identifier: Apache-2.0
.. _gNB-Simulator:


gNBSim
------

gNBSim is the default test tool used in the SD-Core Project (Private 5G project). gNBSim documentation is available
in the gNBSim GitHub repository

* Code Repository: `gNBSim repository <https://github.com/omec-project/gnbsim>`_
* Helm Chart Code: `github repository <https://github.com/omec-project/sdcore-helm-charts/tree/main/5g-ran-sim>`_
* Helm Chart registry: `5g-ran-sim repository <https://github.com/omec-project/gnbsim/pkgs/container/5gc-gnbsim>`_

Handover Testing
""""""""""""""""

gNBSim can test N2-based (AMF-controlled) handover with the ``n2handover`` profile type.
The UE registers and establishes a PDU session through the source gNB (``gnbName``) and is
then handed over to the target gNB (``targetGnbName``). Both gNBs must be defined in the
``gnbs`` pool with different N2 ports and gNB IDs, and both must connect to the same AMF,
because SD-Core does not support handover between AMFs.

.. code-block:: yaml

   - profileType: n2handover
     profileName: profile9
     enable: true
     gnbName: gnb1        # source gNB
     targetGnbName: gnb2  # target gNB
     startImsi: 208930100007580
     ueCount: 1

The remaining profile fields (keys, DNN, slice, PLMN) are the same as for other profiles.
See the sample ``config/gnbsim.yaml`` in the gNBSim repository for a complete example.
A profile for Xn-based handover is not yet available in gNBSim.
