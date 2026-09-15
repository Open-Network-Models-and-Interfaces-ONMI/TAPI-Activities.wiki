### Attendees (minutes scribe was not in attendance so this list may be inaccurate)
* Nigel Davis
* Gabriele Galimberti
* Jonathan Sadler
* Arturo Mayoral
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

Regrets:
* Roshan Joyce

Zoom recording: https://zoom.us/rec/share/LAXVC1P4-CSHL0GBGrIhOL9_1ylvH1lYoBkkO-A8r3WmHRE4zbyji70eLFUQhzcM.wG2hxDRNOWIRpcth

### Discussion Overview
The meeting focused on reviewing open TAPI GitHub issues, TAPI 2.5/2.7 release planning, TAPI OAM maturity, YANG model consistency, PM/OAM modeling, and backward compatibility concerns.

### TAPI 2.5 Requirements Review
- Major outstanding discussions include:
- Mandatory use of TAPI Streaming vs. Notifications.
- Transport mechanisms for streaming (WebSockets, SSE, gNMI).
- Expansion of streaming beyond PMs to broader notification handling.
- Feedback from Fujitsu/Infinera suggests treating TAPI OAM as optional initially due to maturity concerns and unresolved issues.
 
### TAPI OAM Maturity
- Discussion centered on whether TAPI OAM is mature enough for mandatory adoption.
- Participants acknowledged ongoing GitHub issues and differing vendor perceptions regarding readiness.
- Further feedback from vendors is required.
 
### Issue 699: OAM Context and Service Consistency
- Kishore identified differences between data exposed through:
- OAM Context APIs
- Individual OAM Service APIs
- Nigel noted these should originate from the same YANG structures and therefore should not differ.
- Possible causes:
- YANG tree generation errors
- Documentation inconsistencies
- **Action:** Nigel to investigate YANG tree construction and validate the generated models.
 
### Issue 689: Backward Compatibility Concern
- A behavioral/model change was discovered between TAPI 2.5 and 2.6.
- No participant could identify the rationale for the change.
- Concern raised that:
- 2.6 appears to break compatibility with 2.5.
- Backward compatibility was expected and declared.
- **Action:** Nigel to trace the history of the change and determine whether:
- It should be reverted in 2.7.
- There is a valid justification for the incompatibility.
 
### Issue 683: OAM Profile Classification
- Proposal to distinguish analog and digital PMs using profile types.
- Nigel expressed concern that this introduces UI-style filtering semantics into the northbound interface.
- Recommendation was to perform such filtering in consuming applications rather than the model itself.
- **Action:** Nigel to document the intended purpose of `profile-type` and provide further guidance.
 
### Issue 681: Local ID Usage
- Clarification was accepted.
- Issue considered resolved.
- **Result:** Issue closed.
 
### Issue 680: Performance Metric Standardization
- Review of missing PM counter definitions.
- Discussion around:
- Generic versus layer-specific naming.
- Consistency of PM identities (e.g., SES vs. ES-OTU naming).
- Consensus that additional standard PM counters are needed, but they should follow a consistent abstraction model.
- **Action:** Kishore to normalize the proposed PM list and identify handling for proprietary counters.
 
### Issues 682 / Direction Attribute
- Additional comments were added recently.
- Discussion deferred pending review of Roshan's feedback.
- **Action:** Nigel and Kishore to review and respond.
 
### Issue 684: Writable OAM Profiles
- Discussion on enabling profile configuration rather than exposing only read-only attributes.
- Main concern is preserving backward compatibility.
- **Action:** Nigel to review potential implementation approaches.
 
### Issue 685: Operational State Attribute
- Agreement that the operational state should become conditional rather than mandatory.
- Debate focused on whether an MEG is:
- Merely a grouping construct, or
- An operational flow-related entity.
- Consensus leaned toward making reporting conditional when operational state information is unavailable.
- **Action:** Nigel to draft proposed wording.
 
## Process Improvements
- Nigel has been reviewing the backlog of open GitHub issues.
- Issues are being reclassified from:
- **Needs Discussion**
- **Waiting for Input**
- **Ready for Implementation**
- Older issues from 2025 will be reviewed to determine whether they were already resolved by completed work.
 
## Next Steps
### Nigel
- Investigate backward compatibility issue between 2.5 and 2.6.
- Analyze OAM Context vs OAM Service YANG inconsistencies.
- Review writable profile proposal.
- Draft wording for conditional operational-state reporting.
- Continue backlog review and issue triage.
 
### Kishore
- Refine PM counter proposal and normalization.
- Provide additional evidence for OAM/YANG discrepancies.
- Review feedback on direction attribute issues.
 
### Team
- Revisit CMIS modeling when Roshan is available.
- Continue resolving OAM-related issues targeted for upcoming releases.
 
