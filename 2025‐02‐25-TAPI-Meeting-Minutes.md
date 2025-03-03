### Attendees

* Nigel Davis
* Gabriele Galimberti
* Roshan Joyce
* Jonathan Sadler
* Dacian Demeter
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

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
* Not urgent, but will keep active
* OIF design should enable mapping for CMIS object/attributes to OpenConfig and TAPI
* try to get multi-body discussion (ITT, TIP/iETF CCAMP/OIF/TPAI/OpenConfig)
    * want to ensure mappings are practical
    * want to data driven RO attributes; want to avoid delays getting a new plug attribute reported via device NBI

#### Network scale
* chunking vs pagination
* Pagination is an expired draft in RESTCONF (which originated in the device context and hence scale was not a big concern)
* Pagination preferred over chunking retrieves
* not thoroughly discussed in TPAI (could be discussed)
* streaming could be better than repeated retrieves

### Issues Discussed
#### #611: ODU UUID missing in the Use Case 2b definition]
* Should consider using a list of constraints (UUID + list of tribslots) to be able to specify multiple serial hops.
* Need to check if this should apply to multiple layers in the ODU hierarchy
* Kishore to propose a change to the RIA and we will review

#### #610: Clarification regarding the route details that need to be notified, reported upon connections
* gmpls network  / managed plane (multi-vendor = different implementations)
* desired: document notification behaviour
    * re: current route vs nominal route
* need to have all known routed
    * current route should include latency / SRLG / etc (non-current may not is ERO is logical)

#### #609: RIA Regular expression constraints are wrong
* Day one issue - why constrain to alphanumerics + underscore - _**suggestion to remove constraint in 2.6**_, rely on local agreements for systems with limitations and support proper failure response when the managed system's limitation is hit
* Action: each product owner to check internally to see if there are any concerns
* due date: March 1st 2025

#### #608: Streaming UC ST02
* Discussed previously
* Action: Kishore: review and close by March 1st 2025

#### #607: Event Notification Rules
* Update: 
   * Need a clarity about separate notifications for local objects such as CSEP, route, switch, when global objects already have those details published in OBJECT_CREATION and ATTRIBUTE_VALUE_CHANGE events 

#### #606: Switch Control
* Name: need to change mandatory --> optional or conditional 
* Update: recommendation to address this specific case in 2.6 (plus other specific cases identified by March 8th) but leave the general M/C/O review for 2.7 (note that other cases are mentioned in issue #605
* Update - continue to monitor

#### #604: tapi-topology:link object need any RW attributes to support UC 18a/b?
* Update: Needs to be fixed in 2.6 as this is a 2.6 feature
* Nigel added as owner

#### #597: Tr-Tr + protection 
* Update: to be discussed on next call
* OTSiMC missing from diagram on protection path. Should be split at OLP onto both paths
* OTSiMC should be 4-ended "crab shaped" connection (2 regens isolates an OTSiMC on working path)
* ![image](https://github.com/user-attachments/assets/f2c954e7-6d73-47d1-8da7-1819dccaeab2)

#### #594: Deprecated attributes still mandatory in Yang  
* Update: review list next week