### Attendees

* Arturo Mayoral
* Nigel Davis
* Roshan Joyce
* Ronald Zavaleta
* Jonathan Sadler
* Dacian Demeter
* Esther Le Rouzic
* Ken Cinque
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

### Previous Actions
* All: (ongoing) review current TAPI content on github and prepare suggestions for near term activities and next TAPI release
   * create a new issue for proposed content / activities here: https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/issues
* All: (ongoing) The following document has references to many documents that were lost prior to the move to the LF. Please check to see if you have any of the referred documents stored locally.  
   * https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/blob/tapi-team-activities/TAPI-TEAM-ACTIVITIES/Plan/Candidate%2BFeatures%2Bfor%2BFuture%2BReleases%2Bof%2BTAPI%2BSDK%2Band%2BRIA.doc

### Discussion topics
#### TIP document for official TAPI (and other) releases (update)
* https://cdn.mediavalet.com/usva/telecominfraproject/F0YnExHlBU60WgHogyh1_A/XKYYUcuW_UW2ebifhit_xw/Original/TIP_OOPT_MUST-Optical-SDN-Controller-NBI-Technical-Requirements-v2.0%20FINAL-GREEN-ACCESS.pdf
* Document to be updated to reflect 2.1.3 and 2.5 are current supported versions but are exclusive (one or the other active per deployment)

#### Tooling: Yang --> OAS (aka Swagger)
* Evidence that people are using OAS, so can't drop it
* Nigel / Arturo volunteered to try it out and report back to the team
   * No formal support for the tool. the source is available so we may be able to tweak it or get volunteer support from owner

#### 2.6 Delivery
* Proposal:
    * skip the tooling to move Release Candidate to Formal Release
    * if modifications are needed, manually update yang, RIA and OAS - hence only make must have changes
* submit to TST for review period
* Blog? (was written prev for 2.4 but not delivered) - can be done post release
* start parallel release branch for patches
* Actions: 
   * Need to ask TST if LF will publish / advertise the new release (not expecting LF to do this)
   * Determine timeline

#### OIF CMIS (module to host spec)
* is TAPI a candidate for this? The alternate is iETF
* includes capability spec
* TIP: OpenConfig <--> CMIS attribute mapping exercise has been completed

### Issues Discussed
#### #608: Streaming UC ST02
* stream contents not rigidly defined: provide can indicate entity types, storage strategy, record strategy and multiple streams can be used
* WebSocket preferred; SSE acceptable; Kafka deemed heavier weight
* gNMI recommended for PMs (other entity types require non-standard Protobuf work)
#### #607: Event Notification Rules
* generating additional / redundant creation requests
   * documentation mentions "May reduce redundancy"   
   * maybe originated as parallel to iETF notification but may not be required
#### #606: Switch Control
* Name: need to change mandatory --> optional or conditional 
* Part of bigger need to review RIA for M/O/C, loosen restriction and state conditional rules separately
   * Does changing M/O break backward compatibility?
      * O-->M: yes, but can do this if previously would not have worked without a value
      * M-->O: ideally no, but could if systems explicitly reference it in the response 
#### #594: Another M/O case with a twist
* RIA say optional, but yang says "min 1 element", so effectively mandatory (in these cases systems often place a dummy value (empty string, maxint, etc)
#### #604: RW attributes for UC 18a/b
* listed under changes, prev RO
* "config true" not listed on any attributes
#### #603: OTSiMCA
* More clarification required to maintain backward compatibility
#### TR-547 pg 429 inconsistent with pg 432
* need to clarify Inverse multiplexing and direct to DSR mapping (no OTN) are new cases where OTSiMCA exists; other cases remain unchanged
#### UC 2B
* if constraints are not supported, what is the expected response?
* should have general error response such as "Request not supported"
* Also need to check M/C/O of rate/TP/TS