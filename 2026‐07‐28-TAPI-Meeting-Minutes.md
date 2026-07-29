### Attendees
* Nigel Davis
* Arturo Mayoral
* Roshan Joyce
* Jonathan Sadler
* Gabriele Galimberti
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

Zoom recording: https://zoom.us/rec/share/ppdInti9rfIrxKC0OJEQpXIF8XseNTI4M5HZhpdltHYOLWWdNL1M9mzWp87nkftP.kDTfdFERulp9PUQ-

## Key Discussion Topics

### 1. OAM Profile Configuration (Use Case 17C)
- Discussed how OAM profiles are created and which API endpoint should be used.
- Confirmed that TR547 defines the required API operation through a POST to the TAPI Common Context.
- Agreed that the YANG model does not clearly identify the corresponding API endpoint, leading to confusion.
- Identified documentation inconsistencies and duplicate/misnumbered references to Use Case 17C.
 
### 2. OAM Profile Modeling Issues
- Noted that several profile configuration parameters currently appear as read-only despite being needed for profile creation and configuration.
- Agreed that the model requires further review to determine the correct read/write behavior.
- Tagged the issue for consideration in the 2.7 release timeframe.

### 3. Threshold Location and Direction Modeling
- Reviewed concerns with the current threshold location enumeration.
- Determined that the existing model cannot adequately represent combinations such as:
- Near-end/Far-end
- Forward/Backward directions
- Consensus was that the model is incomplete and likely requires new attributes or deprecation of the current approach.

### 4. OAM Job Service and Job Types
- Reviewed OAM Job Service provisioning (Use Case 17D).
- Identified multiple references that still use deprecated OAM Job terminology instead of OAM Job Service and OAM Job Descriptor.
- Agreed that sequence diagrams, workflows, and text need updating for consistency.
- Discussed OAM job types and confirmed they are extensible through augmentation.

### 5. PM Data Collection and Lifecycle Concerns
- Examined how Performance Monitoring (PM) data is collected and exposed through OAM Job Services.
- Clarified that:
- Job schedules define the lifetime of a collection activity.
- PM measurement periods and data retrieval intervals are separate concepts.
- Discussed confusion around:
- Historical PM data
- Deprecated current-data support
- Streaming and snapshot collection mechanisms
- Concluded that lifecycle behavior and PM collection semantics are not fully documented and require additional specification work.

### 6. Deletion and Lifecycle Management
- Noted the absence of delete use cases for:
- OAM profiles
- OAM job services
- Discussed challenges with deleting objects that are referenced by PM history records.
- Agreed that lifecycle and cleanup behavior require further analysis.
 
### 7. Profile Type Classification
- Discussed whether profile types should explicitly distinguish between photonic/analog and digital PM profiles.
- Nigel argued that profile contents already provide the required information and that classification should be handled by applications and user interfaces rather than standardized within TAPI.
- No consensus was reached; further discussion may be required.

### 8. Capability Discovery and Future Discussion
- Gabriele raised questions about capability discovery and operational modes across TAPI releases.
- Nigel shared a capability specification document and advocated for maintaining capability information outside of device-specific models.
- The topic was deferred for a future meeting due to its broader architectural impact.
- Nigel provided a link: https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Activities/blob/main/ContributionsForDiscussions/onmi2026.ND.005_TAPI-CapabilitySpecificationApplicationExplored.docx
 
## Decisions and Agreements
- Use TR547 as the authoritative source for API operation definitions.
- Correct documentation and modeling inconsistencies around Use Case 17C and OAM Job Service references.
- Track several OAM-related issues as candidates for TAPI 2.7 updates.
- Continue reviewing lifecycle management, PM collection semantics, and deletion behavior.

## Action Items
- **Nigel Davis**
  - Review OAM-related issues offline and provide feedback.
  - Investigate fixes for profile configuration and lifecycle concerns.
  - Consider required updates for TAPI 2.7.
- **Roshan Joyce**
  - Update issue comments with meeting conclusions.
  - Track documentation inconsistencies and lifecycle concerns.
- **Brian Johnson**
  - Tag relevant issues for TAPI 2.7 consideration.
  - Share the meeting recording when available.
- **Kishore Kumar**
  - Continue documenting issues and proposed changes.
  - Review discussion outcomes and update issue descriptions as needed.
- **Gabriele Galimberti**
  - Review the capability specification document shared by Nigel.
  - Continue capability discovery discussion in a future meeting.

## Next Steps
- Continue reviewing remaining OAM issues.
- Refine lifecycle definitions for OAM Job Services and PM data.
- Discuss capability discovery, operational modes, and application identifiers in a future session.
- Revisit unresolved modeling questions as part of TAPI 2.7 planning.