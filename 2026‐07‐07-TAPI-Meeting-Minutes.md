### Attendees:
* Nigel Davis
* Arturo Mayoral (second half)
* Ken Cinque (second half)
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

Zoom recording: https://zoom.us/rec/share/jXnCzOZV70QQgQ7zrwPvdXJlTdY2QfOQGxe7aaqZZWwObnPknB74w4b0qZiClmnu.F1IF1JpWAVTRN9Z_


## Overview

The meeting focused on reviewing open **TAPI OAM and Performance Management (PM)** issues raised by Kishore, clarifying model behavior, identifying potential specification improvements, and discussing future work on ZR/ZR+ modeling.

## Key Discussion Points

### Historical PM Data and Local IDs
- Kishore questioned the purpose of the mandatory `local-id` attribute for historical PM records when timestamps already uniquely identify measurement intervals.
- Nigel explained that:
  - `local-id` exists primarily as a list-item identifier within TAPI structures.
  - It supports consistent object referencing independent of problem-space attributes.
  - Implementations may use a timestamp value as the `local-id` if it remains unique.
- The group agreed that the requirement remains valid, but additional clarification may be useful.

### Additional Standard PM Counters
- Kishore identified several ITU-T-defined PM counters that are currently missing from TAPI.
- Nigel agreed these should be added provided duplicates are avoided.
- The preferred approach is to:
  - Extend the existing TAPI enumeration lists.
  - Add counters already standardized by other organizations.
  - Maintain backward compatibility while improving coverage.

### Layer Protocol Qualification
- Discussion focused on how to distinguish signal types (for example Ethernet versus Fibre Channel) within OAM profile configuration.
- Current understanding is that:
  - Layer protocol name and layer protocol qualifier should be used together.
  - Additional examples are needed to determine whether existing qualifiers are sufficient.
- Kishore will document any scenarios where current qualifiers cannot adequately distinguish signal types.

### OAM Profile Definition Issues
- Several questions were raised regarding:
  - OAM profile type usage.
  - Distinguishing photonic versus digital OTN OAM profiles.
  - Missing or unclear descriptions within the model.
- Nigel requested additional references from the YANG model and issue tracker to investigate further.

### OAM Profile API Mapping
- Kishore reported difficulty locating the API definitions referenced by the Requirements and Architecture (RAA) documents.
- The expected API relationships were not easily traceable from the YANG/YAML artifacts.
- Nigel agreed to review the issue and requested supporting references.

### OAM Location Attribute
- Discussion examined whether the OAM location attribute should allow multiple values rather than a single enumerated value.
- This would support vendor implementations that distinguish:
  - Near-end transmit
  - Near-end receive
  - Far-end transmit
  - Far-end receive
- Further analysis is required before any model changes are proposed.

### MEG Operational State
- Kishore questioned whether a MEG operational state should be mandatory.
- After reviewing the model:
  - Nigel determined that the YANG representation treats the operational state as optional.
  - Therefore, the TR547 requirement could potentially be relaxed without creating a compatibility issue.
- Kishore will raise a formal issue documenting the proposal.

### Layer Protocol Consistency Across MEPs/MIPs
- The group discussed whether MEPs, MIPs, and MEGs should share the same layer protocol and qualifier.
- Consensus was that they should naturally inherit the layer characteristics of the monitored point.
- No specification update is currently planned, as the behavior appears self-evident.

### Removal of Overly Restrictive OAM Constraints
- Kishore identified cases where the RAA appears to limit OAM applicability to digital OTN layers.
- Nigel noted that:
  - MEPs and MIPs are generic constructs.
  - They should be usable across photonic, Ethernet, OTN, and other technologies.
- A future issue will identify and remove unnecessary restrictions.

## Actions

- **Kishore**
  - Document his understanding of the local-id discussion in the issue tracker.
  - Raise issues related to:
    - MEG operational state requirements.
    - OAM location flexibility.
    - Generic application of MEP/MIP functionality.
  - Provide references and examples for OAM profile API and profile-type concerns.

- **Nigel**
  - Review YANG and model references associated with the reported issues.
  - Add missing standardized PM counters to the TAPI model.
  - Investigate API mappings and OAM profile definitions.

## Next Steps

- Roshan's document was deferred because key participants were unavailable.
- Arturo requested time in the next meeting to present an updated TIP technical requirements document and gather feedback from the TAPI group.
- The group agreed to continue reviewing outstanding modeling issues in future sessions.
