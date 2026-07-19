### Attendees
* Nigel Davis
* Arturo Mayoral
* Roshan Joyce
* Jonathan Sadler
* Gabriele Galimberti
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

Zoom recording: https://zoom.us/rec/share/GTzlFfv9bd_HnbZzn7bnZqUBb7gynS3OW6LozDMF1i4XTiYLA4PpNue57gZ3j_fp.ZZz5lYd6IxQLOFPS


## Overview
The discussion focused on TIP technical requirements updates, CMIS/OpenConfig mapping, TAPI streaming versus notifications, and outstanding TAPI modeling issues. The group reviewed progress on the TIP Technical Requirements Document (TRD) and discussed implementation considerations for TAPI 2.5.x deployments.

## Key Discussion Topics

### CMIS and OpenConfig Mapping
- TIP analysis is currently focused on **CMIS 5.3** and **Coherent CMIS 1.4**.
- Key areas of interest include:
  - Application descriptors and operational mode mapping.
  - Transceiver mode profile mapping.
  - Enhanced support for larger numbers of advertised applications.
  - Backward compatibility analysis across CMIS versions.
- An action remains to document which mappings depend on specific CMIS releases.

### TIP Technical Requirements Document (TRD)
- TIP has released the first draft of its updated technical requirements document aligned with:
  - **TAPI 2.5.x**
  - **TR-547**
  - **TR-548**
- The document defines requirements for domain controllers and optical SDN controllers.
- The draft is currently open for community review.
- Comment deadline: **August 7**.
- Expected publication timeline:
  - Review and resolution during August.
  - Potential release in early September.

### TAPI Streaming vs. TAPI Notifications
- Ongoing discussion about whether TAPI streaming could become the preferred event delivery mechanism.
- Motivations include:
  - Simplifying integrations.
  - Supporting eventual consistency and failure storm protection.
  - Reducing the number of event mechanisms clients must implement.
- No decision has been made to deprecate TAPI notifications.
- Existing notification implementations and deployments must be considered.

### RESTCONF Notifications
- Confirmed that:
  - **RESTCONF notifications** and **TAPI streaming** are independent mechanisms.
  - TR-547 and TR-548 definitions remain orthogonal.

### Streaming Transport Options
- Discussion covered:
  - WebSocket-based streaming (current approach).
  - gNMI/gRPC alternatives.
  - ProtoBuf versus JSON encodings.
- gNMI could be extended beyond performance-monitoring use cases, although ProtoBuf enumeration requirements introduce additional complexity.

### Kafka Discussion
- Kafka was considered during the original TR-548 design.
- It was intentionally not exposed directly to clients due to concerns about complexity and technology dependency.
- The architecture remains conceptually compatible with Kafka-style implementations.
- Future consideration of Kafka-based interfaces remains possible.

### Performance Monitoring (PM)
- Discussion focused on:
  - TAPI gNMI streaming for PM data.
  - Data filtering limitations in TR-548 streaming.
  - Tradeoffs between server-side filtering and client-side filtering.
- Current state-of-the-art approach remains:
  - OAM jobs for data selection.
  - TAPI gNMI streaming with ProtoBuf encoding for efficiency.

### Event Stream Definitions
- Potential need for standardized event stream categories was discussed, including:
  - Management alarm streams.
  - Topology alarm streams.
  - Context-based alarm streams.
- Goal is to improve interoperability and reduce implementation ambiguity.

## Open Issues and Actions

### Nigel Davis
- Review and respond to Roshan's spreadsheet comments.
- Review Kishore's comments and issue updates.
- Investigate:
  - Fault condition determination definitions.
  - Local ID clarification issue.
  - OAM profile type proposal.
- Respond to proposed layer protocol qualifier attribute for links.

### Arturo Mayoral
- Provide CMIS version dependency and backward-compatibility analysis.
- Continue collecting TIP TRD feedback.
- Share repository access information with participants as required.

### Kishore Kumar
- Submit issue regarding virtual equipment/card modeling.
- Continue documenting observations related to:
  - OAM location attributes.
  - Local IDs.
  - Operational state behavior.

### Roshan Joyce
- Prepare inter-domain links presentation for the next meeting.
- Review Nigel's feedback once available.

## Decisions

- No architectural decisions were finalized.
- RESTCONF notifications and TAPI streaming were confirmed to be independent.
- TIP TRD review remains open through **August 7**.
- Community feedback is encouraged before finalizing requirements.

## Next Meeting

- **Next week's meeting is cancelled** due to participant availability.
- Future meeting topics:
  1. Review of Roshan's ZR/ZR+ spreadsheet and related feedback.
  2. Discuss and provide feedback on Rochan's Inter-domain links presentation 
