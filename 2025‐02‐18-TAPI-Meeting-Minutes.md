### Attendees

* Nigel Davis
* Gabriele Galimberti
* Jonathan Sadler
* Dacian Demeter
* Kishore Kumar Kowthalam Gajula
* (possibly others participating as listeners)

### Previous Actions
* All: (ongoing) review current TAPI content on github and prepare suggestions for near term activities and next TAPI release
   * create a new issue for proposed content / activities here: https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/issues
* All: (ongoing) The following document has references to many documents that were lost prior to the move to the LF. Please check to see if you have any of the referred documents stored locally.  
   * https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/blob/tapi-team-activities/TAPI-TEAM-ACTIVITIES/Plan/Candidate%2BFeatures%2Bfor%2BFuture%2BReleases%2Bof%2BTAPI%2BSDK%2Band%2BRIA.doc
   * TIP Document to be updated to reflect 2.1.3 and 2.5 are current supported versions but are exclusive (one or the other active per deployment)
  
### Discussion topics

#### Tooling: Yang --> OAS (aka Swagger)
* Nigel / Arturo volunteered to try it out and report back to the team
   * Nigel made an attempt to use the tools, ran into a roadblock, will continue and report back next week

#### 2.6 Delivery
* Discussion deferred to subsequent meeting with more attendees (including Arturo)
* Suggestion to have a Review on the March 4th call, changes in by March 1st.

#### OIF CMIS (module to host spec). Is TAPI a candidate for this?
* Update (Jonathon): Should we share the OIF yang? Do we need a joint meeting? Nigel to leverage relationship to discuss and report back 

#### OTSI MCG CS endpoint spec (Kishore)
* Can this be used for UC 1F and 2C 
* Action: Kishore to create an issue, provide proposed change for UC description (text + reference to diagrams if needed)

#### UC 2B (Kishore) ODU channel (UUID) constraint missing (applies to 2.1.3+)
* Action: Kishore to create an issue
* Next week: Assess for change in 2.6, apply backward to 2.1.3 and 2.5

### Issues Discussed
#### #609: RIA Regular expression constraints are wrong
* Day one issue - why constrain to alphanumerics + underscore - _**suggestion to remove constraint in 2.6**_, rely on local agreements for systems with limitations and support proper failure response when the managed system's limitation is hit
* Action: each product owner to check internally to see if there are any concerns
* due date: March 1st 2025

#### #608: Streaming UC ST02
* Discussed previously
* Action: Kishore: review and close by March 1st 2025

#### #607: Event Notification Rules
* generating additional / redundant creation requests
   * documentation mentions "May reduce redundancy"   
   * maybe originated as parallel to iETF notification but may not be required
* Update: 
   * Deep assessment required (to remove details about entities that haven't changed, since this was explicitly added to the spec for some reason)
   * Suggestion to take up in 2.7, possible roll backward into 2.5 and 2.6
   * Kishore raised that vendors should be able to remove redundant information in the interim; Nigel concerned about info truly being redundant or not  

#### #606: Switch Control
* Name: need to change mandatory --> optional or conditional 
* Update: recommendation to address this specific case in 2.6 (plus other specific cases identified by March 8th) but leave the general M/C/O review for 2.7 (note that other cases are mentioned in issue #605

#### #604: tapi-topology:link object need any RW attributes to support UC 18a/b?
* Update: Needs to be fixed in 2.6 as this is a 2.6 feature

#### #603: OTSiMCA
* Update: Nigel updated wording and updated in 2.6 RIA; reviewed quickly in-call, no objections

#### #597: Tr-Tr + protection 
* Update: to be discussed on next call

#### #594: Deprecated attributes still mandatory in Yang  
* Update: to be discussed for 2.6; any controversial ones to be deferred for due diligence in 2.7

#### #590: Proto file for tapi-gnmi-streaming

* Update: Should have a review on March 11th, prior to delivery to TST on March 14th.