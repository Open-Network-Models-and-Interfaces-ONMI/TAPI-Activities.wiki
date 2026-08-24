### Attendees (minutes scribe was not in attendance so this list may be inaccurate)
* Nigel Davis
* Roshan Joyce
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

Unknown:
* Arturo Mayoral
* Jonathan Sadler
* Gabriele Galimberti

Zoom recording: https://zoom.us/rec/share/AupXqO4OPBEU_NyMSH6F_Zh9i7rM8eX_bMyz-fmRyKz51J1AIF9YLksim5uXGnB9.T5VC5MysjK7Z1rYa 

### Meeting Summary 

#### General
* Brief informal discussion at the start about Linux Foundation account details, AI behavior, and participant availability.
* Nigel noted he will be on vacation for the next two weeks but may intermittently review and update issues.
* The group agreed to continue progressing issues through GitHub discussions and comments while Nigel is away.
 
#### Release 2.7 Planning
* Nigel reviewed the issue backlog and tagged several items as "needs discussion on call."
* Priority is to complete 2.7 updates first, then backport compatible fixes to 2.5.
* The team discussed working through open issues to determine what can realistically be delivered in the 2.7 release.
 
#### Control Plane
* Nigel reported that recent control plane discussions did not impact the planned TAPI work.
* Two candidate approaches remain under consideration: IETF work and TAPI.
* Planned updates include UML and YANG additions to identify control-plane entities while maintaining backward compatibility.
* Nigel intends to update TL507 and align it with current ITU documents.
 
#### Pluggable and CMIS Modeling
* The team agreed to use a lightweight initial model for pluggable back-side bus failures rather than introducing detailed lane-level modeling.
* Roshan and Nigel discussed CMIS flow-property support and agreed to focus on a practical subset of attributes for Release 2.7.
* Additional attributes can be added in future releases.
 
#### PM Data Modeling
* Roshan proposed a more generic mechanism for adding and reporting PM parameters.
* Nigel agreed with the long-term objective of allowing PM parameters to be introduced without requiring a full release cycle update.
* Discussion focused on balancing extensibility with type safety and validation.
* The group agreed to explore a generic identity-based reporting mechanism while preserving compatibility with existing first-class fields.
 
#### PM Identity Coverage Issue
* Roshan demonstrated how PM parameter identities are currently used in requests but not consistently in responses.
* The team agreed that responses should be able to use PM identities as a generic mechanism.
* Existing first-class fields will remain supported for backward compatibility.
* Future deprecation of first-class fields may be considered, but no immediate deprecation is planned.
* Roshan will propose corresponding documentation updates for TR547.
 
#### Deprecation Handling
* Nigel proposed explicitly marking deprecated elements in both UML and YANG comments using a simple "This is deprecated." statement.
* The goal is to maintain alignment between UML and YANG artifacts without requiring full regeneration.
* No objections were raised to this approach.
 
#### Documentation and Issue Review 
* Nigel reviewed several open issues and identified a few documentation inconsistencies, including possible diagram/text inversions.
* Additional review will be performed offline to determine required updates.
* The team agreed to continue resolving issues through documented comments and proposed changes.
 
#### OAM Job Service Discussion 
* Roshan raised issues with OAM job-service definitions and response examples.
* The group discussed making OAM job types more generic rather than defining highly specialized job types for individual monitoring functions.
* A potential direction is to introduce broad monitoring job categories and eventually deprecate overly specific job types.
 
#### Action Items
* Nigel:
  * Update control-plane UML/YANG changes and associated documentation.
  * Complete review of CMIS and PM-related issues.
  * Add deprecation markings to UML and YANG models.
  * Update issue comments and review documentation inconsistencies.
 
* Roshan:
  * Propose TR547 documentation updates for the PM identity mechanism.
  * Review Nigel's comments and continue issue discussions.
  * Suggest generalized OAM job-type definitions.
 
* Team:
  * Continue reviewing and resolving GitHub issues during Nigel's vacation period.
  * Decide next meeting timing based on issue progress and discussion needs.