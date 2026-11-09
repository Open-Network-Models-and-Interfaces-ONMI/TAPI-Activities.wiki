### Attendees (based on recording)
* Nigel Davis
* Kishore Kumar
* Roshan Joyce
* Gabriele Galimberti

Recording:
https://zoom.us/rec/share/G8HMUWKwZzMNH4IF4ndOmURnv_McCOUo7-AQ0l-LxuAtSYJtfT9cfsWJWzXm7sg.8_bjOCUJpLMu0teg

### Release Planning
* TAPI 2.7 delivery has additional flexibility, with operators indicating that a November timeframe is acceptable.
* Backward compatibility and correcting compatibility issues are considered more important than accelerating the 2.7 release.
* Several lower-priority or complex items were proposed for deferral to TAPI 2.8.

### Key Technical Discussions
* Operational State / MEG: The operational-state pack is optional and contains both lifecycle and operational state. Where a MEG represents behavioral functionality, operational state should be mandatory; where it is simply a grouping, the pack may be omitted.
* TAPI client-configured attributes: Further clarification is required around how client-configured intent is represented versus the actual network state exposed through CEPs.
* OAM / PM modeling: Roshan proposed a TAPI OAM extension YANG module as a working location for several OAM enhancements. This includes improving metric value types to represent values such as absolute counters in addition to minimum, maximum, and average.
* Snapshot streaming: Snapshot streaming was discussed as a possible mechanism for retrieving current values.
* YANG augments: Nigel will verify that the required augmentation structure is valid and acceptable to YANG tooling.
* TR547: Some issues require changes to both TR547 text and associated sequence diagrams.
* Backward compatibility: Significant unexpected differences between TAPI 2.5.2 and 2.6 need investigation. The intention is to restore compatible behavior for 2.7 where appropriate.
* YANG references: The preferred solution for configuration objects referencing read-only objects is to use ''require-instance false'' rather than changing the writability of the model.

### Multi-Domain Optical Control
* The group discussed an architecture where individual domain controllers retain local autonomy for path computation and optical power management.
* An upper-level controller/orchestrator needs visibility of inter-domain links and relevant optical information.
* Optical transmit/receive power and expected span-loss information may need to propagate through TAPI to support end-to-end power equalization.
* Planned inter-domain links may need to be explicitly supplied where proprietary discovery mechanisms cannot operate across vendor/domain boundaries.
* Nigel will review Roshan's material and determine how the required information should be represented in the TAPI model.

### Items Proposed for TAPI 2.8
* Simultaneous computation of multiple diverse connectivity services was moved toward 2.8 because it requires substantial changes to connectivity-service modeling and inter-service constraints.
* Standardization of some resilience-related behavior was proposed for 2.8.
* Notification behavior and alignment with streaming semantics are candidates for 2.8, subject to Kishore's review.
* Other incomplete items may also move to 2.8 if sufficient proposals cannot be prepared for the next review.

### Actions 
* Nigel: Review outstanding issues, Roshan's OAM/YANG proposals, backward-compatibility problems, YANG augmentation behavior, and the existing spreadsheet material.
* Nigel: Produce sketches/proposals for the intent-based link creation approach and the corrected YANG reference solution.
* Nigel: Investigate why the substantial 2.5/2.6 model differences occurred and determine the appropriate 2.7 correction.
* Kishore: Review the proposed MEG operational-state clarification and provide comments.
* Kishore: Review the notification-semantics issue and advise whether it should remain in 2.7 or move to 2.8.
* Roshan: Refresh and clarify the multi-domain optical-power-management proposal as needed.
* The group will review progress on these actions at the next meeting.

== Overall Outcome ==
The meeting primarily focused on reducing and clarifying the TAPI 2.7 workload. The group agreed to prioritize backward compatibility and necessary model corrections, while moving several complex or insufficiently developed enhancements toward TAPI 2.8. Significant follow-up work remains around OAM/PM modeling, operational-state semantics, YANG correctness, multi-domain optical power management, and compatibility between releases.