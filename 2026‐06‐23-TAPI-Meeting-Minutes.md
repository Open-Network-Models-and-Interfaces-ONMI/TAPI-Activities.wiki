### Attendees
* Nigel Davis
* Roshan Joyce
* Jonathan Sadler
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

Zoom recording: https://zoom.us/rec/share/fj0KtffrzDes4JxR7pjUppcvnBno3O2WVO7NuzcomRwHd8A13wbPIWSe3mQvOdYv.yiM6CMmBwsdOYjry


## Overview

The meeting focused on planning for **TAPI 2.7**, progress on **ZR/ZR+ transceiver modeling**, model convergence activities with **TIP/OpenConfig/IETF**, and resolution of several open modeling questions.

## Key Discussion Points

### TAPI 2.7 Schedule
- TIP approved delaying the TAPI 2.7 release to the end of **September**.
- The extension provides time to complete:
  - ZR/ZR+ pluggable modeling
  - SDN/ASON control-plane modeling enhancements
- Current operator and vendor stakeholders appear comfortable with the revised timeline.

### Control Plane Modeling
- Nigel provided an update on ongoing work related to ASON/ASTN control-plane modeling.
- Requirements have been driven by Bell Canada, Telefónica, and ITU-T-related activities.
- The objective remains to complete the modeling work in time for inclusion in TAPI 2.7.
  - ITU draft imminent - G.7702 appendix 
- Nigel expects additional discussions during upcoming industry meetings and plans to resume progress afterward.

### ZR/ZR+ Model Convergence
- The group revisited efforts to align transceiver models across:
  - TAPI
  - IETF
  - OpenConfig
  - TIP
  - OIF/CMIS
- Arturo's action item remains to share the TIP mapping spreadsheet once available.
- In the meantime, the team agreed to continue analysis using the existing IETF-based spreadsheet since it already consolidates attributes from multiple models.

### Virtual Representation of External Pluggables
- Arturo raised a discussion point regarding the need to model pluggable optics that are outside the controller's direct administrative domain.
- Participants discussed whether TAPI may need a "virtual" representation of such pluggables.
- This led to a broader discussion around:
  - Multi-controller architectures
  - Ownership of pluggable optics inside packet devices
  - Power, thermal, and operational constraints
  - Whether optical controllers should directly configure pluggables or interact indirectly through packet controllers
- The group agreed this is a broader architectural challenge extending well beyond ZR/ZR+ use cases.

### ZR/ZR+ Attribute Analysis
- Nigel and Roshan reviewed portions of the transceiver mapping spreadsheet.
- Discussion focused on:
  - Line coding bitrate attributes
  - Modulation formats
  - Baud rates
  - Alignment with existing TAPI and IETF Layer-0 models
- Initial conclusion:
  - No immediate need for new TAPI line-coding identities.
  - Existing modulation-format and baud-rate constructs may already cover coherent ZR/ZR+ requirements.
  - Additional review of the latest IETF Layer-0 model updates is needed.

### Performance Monitoring (PM) Modeling
- The team examined how metrics such as OSNR should be represented.
- Discussion centered on whether measurements should be:
  - Single instantaneous values, or
  - Structured performance metrics containing minimum, maximum, average, and threshold information.
- Existing TAPI PM structures were reviewed as potential templates.
- Nigel agreed to investigate earlier modeling work that defined generalized measurement patterns.

### Open Issues Review
- Kishore presented an issue related to alarm modeling and native alarm handling.
- The group clarified that:
  - Native alarms should use the `DC_NATIVE` detected-condition identity.
  - The vendor-specific alarm text should be carried in the native name field.
- This clarification is expected to resolve the issue.

## Actions
- **Nigel**
  - Complete and distribute spreadsheet review comments.
  - Share additional guidance on performance metric structures.
  - Continue control-plane modeling activities.
- **Roshan**
  - Continue attribute mapping analysis.
  - Review the latest IETF Layer-0 model updates.
- **Kishore**
  - Update the native alarm issue with the agreed clarification and seek closure.
- **Arturo**
  - Share the TIP/OpenConfig mapping spreadsheet when available.

## Next Meeting

- The following week's meeting will likely be cancelled due to scheduling conflicts and holiday timing.
- Outstanding issues will be revisited in the subsequent meeting.
