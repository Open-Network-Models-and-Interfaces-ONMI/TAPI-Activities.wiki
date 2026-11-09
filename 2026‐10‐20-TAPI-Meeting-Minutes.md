### Attendees (from the recording)
* Nigel Davis 
* Gabriele Galimberti
* Jonathan Sadler

### Recording
https://zoom.us/rec/share/DuP7DjZ-LDZ4RvY2Upev9HI8d2Xb32_9MwCRkKXpjm4C5KadPn0MKuBGs8KRUa8v.FKob-ae9bfD4rtzR

### Key Discussion

- **TR-547 / Control Plane**
  - Nigel has primarily been working on the TR-547 control-plane material.
  - Model additions are being documented, including formal **view names**, **view entity names**, properties, and supporting diagrams.
  - Nigel identified a missing modeling concept for describing **capacity allocation/mapping between network elements and their underlying NEPs**.
  - This information is needed to describe how available capacity can be requested and whether that capacity is dedicated or shared.
  - Nigel plans to add a proposed property/model structure and supporting text to the document.

- **Control-Plane Package**
  - Nigel aims to complete the diagrams, explanatory text, and proposed capacity-allocation additions by the **end of the week**.
  - The resulting ASON/ASTN control-plane package should then be ready for review.

- **TAPI 2.5 vs. 2.6 Compatibility**
  - Gabriele noted that Kishore has identified multiple differences between **TAPI 2.5 and 2.6**, several of which are not backward compatible.
  - Nigel considers this significant and intends to investigate how these changes were introduced.
  - The intent is to restore or incorporate the required **2.5-compatible behavior/capabilities** into the current model.

- **Open Issues**
  - Several issues remain assigned primarily to Nigel, Kishore, and Roshan.
  - With Kishore and Roshan unavailable, the group decided there was limited value in reviewing those issues during this call.
  - Nigel will dedicate additional time to resolving his outstanding issues after completing the control-plane work.

- **External Tooling Proposal**
  - An issue/comment from Steve Orobeck offers potential tooling assistance through a small company.
  - The group agreed that testing or participating with freely provided tooling could be useful.
  - There is currently **no expectation or agreement to purchase tooling or paid services**.
  - Brian and Nigel will review the proposal offline and determine how to respond.

### Actions

- **Nigel**
  - Complete the TR-547 control-plane updates and diagrams.
  - Add the proposed capacity-allocation/mapping model.
  - Raise an issue documenting the capacity-allocation requirement.
  - Investigate TAPI 2.5 vs. 2.6 compatibility differences and restore required 2.5 capabilities.
  - Continue working through outstanding issues.

- **Brian / Nigel**
  - Review Steve Orobeck's tooling proposal offline and determine an appropriate response.

### Scheduling

- Brian will be traveling in **India** next week.
- Nigel and Jonathan also have conflicting travel/meeting commitments.
- The group agreed to **cancel next week's meeting**.
- Nigel will use the additional time to make progress on the outstanding control-plane and TAPI issues before the following meeting.

### Overall

The main focus remains completing the **TR-547 control-plane model**, particularly the missing capacity-allocation relationship, while resolving significant **TAPI 2.5/2.6 backward-compatibility issues**. The group shortened the meeting to allow more time for implementation work and plans to resume after next week's cancellation.