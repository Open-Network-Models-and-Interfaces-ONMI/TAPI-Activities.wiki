### Attendees
* Nigel Davis
* Kishore Kumar Kowthalam Gajula

Zoom recording: https://zoom.us/rec/share/V4SCD7nqt53WU3fhneNoT2_OsuTUq4xtv9ZQ1_GEcnsf6P3wN6zRLXnkUwhlzQk.Szdvx_4foSA_AEaH

## Summary
Nigel and Kishore reviewed the backlog of TAPI issues, with particular focus on TAPI 2.7, OAM/YANG augmentation behavior, and items awaiting clarification or input.
 
### TAPI 2.7 Status
- The original end-of-September target will not be met.
- A tentative **end-of-November** target has been communicated to Arturo, pending feedback from TIP operators.
- The main TAPI 2.7 features are:
- **Control plane support**
- **Pluggables**
- Control-plane work is nearly complete; further pluggables work requires Roshan's participation.
- Smaller fixes and clarifications may remain in 2.7, while larger items will be deferred to **TAPI 2.8**.
- Snapshot streaming is another possible 2.7 item, but the required specification text is incomplete and its inclusion is considered risky.
- Bell Canada was identified as an operator with interest in the control-plane functionality.
 
## OAM / Digital OTN YANG Clarification
A significant portion of the meeting clarified how **YANG augments** work between the TAPI OAM and Digital OTN modules.
 
Key conclusions:
 
- The **TAPI OAM tree remains independent** of modules that augment it.
- Digital OTN-specific OAM attributes are defined as augments in the **Digital OTN module**, not reproduced in the OAM tree.
- The dependency is one-way:
- Digital OTN may depend on and augment OAM.
- OAM does not depend on or reference Digital OTN.
- This is standard **YANG modularity/augmentation behavior**, not behavior specific to TAPI.
- When instance data is retrieved through an OAM API, applicable Digital OTN augmented attributes **will still appear in the returned data/JSON** when supported and present.
- Vendors therefore need to implement the base model together with applicable augmenting modules when constructing API responses.
 
## Issue Review
Several outstanding issues were reviewed and moved toward either clarification, input, closure, or deferral to 2.8. Topics included:
 
- OAM profile type semantics.
- Direction and location attributes for OAM history.
- Proposed OAM/YANG extensions.
- Distinguished OTS/RMS link modeling.
- Alarm reporting and dangling SIP behavior.
- Protection modeling and multiple levels of lower connections.
- Connectivity-service discovery behavior.
- Detected-condition attributes.
- Namespace clarification.
- Event object modification attributes.
 
## Actions
 
### Nigel
- Post the explanation of YANG/OAM augmentation behavior.
- Review and respond to several issues currently waiting on his input.
- Clarify the intended use of the **OAM profile type** attribute.
- Continue working through remaining TAPI 2.7 issues.
- Obtain operator feedback on the proposed TAPI 2.7 schedule.
 
### Kishore
- Review Nigel's explanation of the OAM/Digital OTN augmentation issue and close the issue if satisfied.
- Review Roshan's proposed OAM/YANG extension for direction/location information.
- Review Nigel's comments on several older outstanding issues and confirm whether they can be closed.
- Provide requested clarification/text for issues requiring additional scenarios or model definitions.
- Mark issues as **Needs Discussion** where additional discussion is required.
 

