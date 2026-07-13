### Attendees:
* Nigel Davis
* Roshan Joyce
* Jonathan Sadler
* Kishore Kumar Kowthalam Gajula

Zoom recording: https://zoom.us/rec/share/l_meNapjcrhZmRwsOdvSKG45P9KnMVPHI4DseuOkhJj-DZLhJYinb36rfjR29lLj.DulVQWvj1Xleylzu


Summary

## Overview

This TAPI working-group meeting focused primarily on **ZR/ZR+ pluggable modeling**, **TAPI 2.7 planning**, and the mapping of **CMIS/IETF/OpenConfig transceiver attributes into TAPI**.

## Key Points

### Meeting Administration
- Nigel hosted due to Brian's absence and noted that the previous week's meeting was effectively canceled because of low attendance.
- Kishore joined later and took over chairing responsibilities.

### TAPI 2.7 Release
- The group agreed that **TAPI 2.7 should be postponed by one quarter** because key work items are not yet complete.
- The delayed items are:
  - ZR/ZR+ pluggable modeling
  - SDN/ASON control-plane modeling
- Arturo confirmed TIP operators were aware of and comfortable with the delay.

### SDN/ASON Control Plane Work
- Nigel reviewed ongoing work based on requirements from Bell Canada and alignment with ITU-T recommendations.
- The team believes the core requirements are understood and only the detailed modeling work remains.

### ZR/ZR+ Modeling Discussion
- Roshan presented a spreadsheet comparing ZR/ZR+ attributes against existing TAPI support.
- The group reviewed how configuration, state, and performance parameters should be represented in TAPI.
- Discussion centered on:
  - Operational modes
  - Channel frequency
  - Output power
  - Line coding and bit rates
  - Pre-FEC BER and other transceiver metrics

### Capability vs State Information
- A major theme was distinguishing:
  - **Capabilities** (what a transceiver can do)
  - **State/Performance** (what it is currently doing)
- Nigel argued that capability information is fundamentally different because it should be known **before purchasing or deploying a module**, not discovered from a live device.
- The group generally agreed that capability modeling requires special treatment and should be considered separately from operational telemetry.

### CMIS → OpenConfig → TAPI Mapping
- Arturo described TIP's ongoing work mapping **CMIS transceiver attributes to OpenConfig models**.
- The mapping is nearing completion and will be published as part of a TIP deliverable.
- The group agreed this work could provide a useful foundation for future TAPI mappings.

### Industry Model Alignment
- Arturo raised concern that multiple organizations (TIP, IETF, OpenConfig, TAPI, and OIF/CMIS) are solving similar modeling problems independently.
- He suggested forming a broader cross-industry collaboration to converge on a common transceiver capability model.
- Nigel agreed that avoiding model divergence would be beneficial.

## Actions and Next Steps

- Roshan will upload the updated spreadsheet with comments and continue expanding the analysis.
- Nigel will share a contribution he prepared on capability modeling and transceiver descriptions.
- Arturo will continue CMIS/OpenConfig mapping work and explore opportunities for broader industry coordination.
- Future meetings will focus mainly on **configuration, state, and performance attributes**, while the more complex capability-model discussion will be deferred for later.

## Outcome

The group confirmed a delay of **TAPI 2.7**, reviewed progress on **ZR/ZR+ transceiver modeling**, agreed to continue refining **TAPI mappings for configuration and operational-state attributes**, and identified the need for broader industry alignment on **transceiver capability modeling**.
