## Welcome to the ACI-Endpoint-Update-App wiki!

The App was made public on 11/01/2022.

## Update History

12/06/2022
1. Removed the limit of maximum 64 characters for dynamic object names.
2. Suppressed the underline EPG info when the corresponding ESG info is present.

03/17/2023
1. Resolved CSCwe47470: IP mappings of a referenced dynamic object remains zero.
2. Removed deprecated CLI command "forward-reference" on ASA version 9.18 or later.
3. Enhancement: Push L3Out ExtEPGs as dynamic objects on FMC.

03/29/2023
Resolved CSCwe84806: Host mistakenly identified as EPG/ESG in a corner case.