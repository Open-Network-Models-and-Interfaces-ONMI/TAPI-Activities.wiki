### Attendees (minutes scribe was not in attendance so this list may be inaccurate)
* Gabriele Galimberti
* Roshan Joyce
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

Zoom recording: https://zoom.us/rec/share/QYghwSq7fRSv89OJX3Ygc4jjAae5CKeka6hOXLW7mbFstuZOL8Pda0c3rf7bBO0q.ERkQhNh_8j7Syoll

## Overview
The meeting focused on reviewing newly raised TAPI issues related to transceiver application identifiers, operational mode representation, profile modeling, and backward compatibility between releases 2.5 and 2.6. With Nigel unavailable, the team concentrated on clarifying existing model behavior and identifying items that require further discussion in a future meeting.
 
## Key Discussion Points
 
### Application Identifier Modeling (2.5 vs 2.6)
- Gabriele raised concerns about changes made to the application identifier model between releases 2.5 and 2.6.
- Discussed how the 2.6 model separates standard and vendor-specific (organizational/proprietary) application codes more explicitly.
- Gabriele noted that the new model is structurally preferable but questioned its backward compatibility with implementations based on 2.5.
- The group agreed that supporting both standard and proprietary application codes simultaneously is a valid use case.
 
### Provisioning of Operational Modes
- Gabriele highlighted that many modules, such as ZR+, support multiple operational modes (for example, 100G, 200G, 300G, and 400G).
- Concern was raised that application identifiers appear to be modeled as read-only, making it unclear how a controller selects and provisions a specific operational mode.
- Discussion focused on how controllers communicate supported capabilities and selected operating modes.
 
### Capability and Profile Representation
- Roshan explained that multiple operational modes can be represented using multiple **Profile** objects.
- Each operational mode is represented by a separate profile with its own UUID.
- A Service Interface Point (SIP) can advertise a list of supported profile UUIDs.
- When creating a service, a higher-layer controller can select the desired profile and operational mode through the connectivity service endpoint configuration.
- This explanation addressed Gabriele's concern regarding representation of multiple supported capabilities.
 
### UUID and Controller Behavior
- Clarified that profile UUIDs are controller-generated identifiers and are not tied directly to hardware module identifiers.
- Multiple profiles can represent capabilities associated with the same physical module while still maintaining unique UUIDs.
- The mapping of profiles to hardware capabilities is considered an implementation decision within the controller.
 
### Additional OAM Modeling Observation
- Kishore noted a potential discrepancy between:
- APIs used to retrieve a specific OAM service.
- Bulk context retrieval mechanisms.
- The attributes returned appear inconsistent between the two approaches.
- Kishore plans to document the issue and provide a concrete example for review.
 
## Decisions
- The issue regarding representation of multiple operational modes appears to be addressed through the existing profile model approach.
- Roshan will document the explanation in the corresponding issue so it can be reviewed and potentially closed.
- More complex modeling questions involving Nigel will be deferred until the next meeting.
 
## Action Items
 
### Roshan
- Add a detailed explanation to Gabriele's issue describing how multiple operational modes are represented using profiles and service interface points.
- Update the issue with model references and examples.
 
### Gabriele
- Review Roshan's explanation and close the related issues if satisfied with the resolution.
- Continue tracking concerns related to application identifier evolution and compatibility.
 
### Kishore
- Create a new issue describing the observed discrepancy between OAM service APIs and bulk context representations.
- Provide specific examples to support future discussion.
 
### Team
- Revisit open modeling issues when Nigel returns.
- Continue discussion on backward compatibility and application identifier evolution in upcoming meetings.