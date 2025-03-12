### Attendees

* Nigel Davis
* Gabriele Galimberti
* Dacian Demeter
* Arturo Mayoral
* Ken Cinque
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

### Previous Actions
* All: (ongoing) review current TAPI content on github and prepare suggestions for near term activities and next TAPI release
   * create a new issue for proposed content / activities here: https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/issues
* All: (ongoing) The following document has references to many documents that were lost prior to the move to the LF. Please check to see if you have any of the referred documents stored locally.  
   * https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/blob/tapi-team-activities/TAPI-TEAM-ACTIVITIES/Plan/Candidate%2BFeatures%2Bfor%2BFuture%2BReleases%2Bof%2BTAPI%2BSDK%2Band%2BRIA.doc
* TIP Document to be updated to reflect 2.1.3 and 2.5 are current supported versions but are exclusive (one or the other active per deployment)
* Nigel / Arturo volunteered to try Yang --> OAS (aka Swagger) and report back to the team
### Discussion topics

#### 2.6 Delivery

* Timeline
   * Submit to TST on March 21st to start 2 week review period

* Follow-up
   * Blog? (was written prev for 2.4 but not delivered) - can be done post release
          * Action for next week - check 2.5 blog to update for 2.6?
   * start parallel release branch for patches

* Brian to poke Lyndon and steering team about process to call for review of 2.6 
    * who will send the call for review and to whom?
    * who should be notified of availability once declared?
    * publicity: do we need to interact with TLF for publishing the TAPI release - place to post a blog? 

#### 2.6 Issue status

##### Nigel captured the action items for delivery of 2.6 in issue https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/issues/613
* rather than duplicate (and create a stale copy), please refer to issue 613

##### Moved to approved: 

* 617 Errors in protobuf file
* 604: Does tapi-topology:link object need any RW attributes to support UC 18a/b?
   * the general config-false issue should be added to the 2.7 list
* 603: Introduction of OTSiMCA lpq for Connectivity Services need more clarification in TR547 v3.2 to keep backward compatibility
* 594 Some deprecated or non-described fields are made mandatory in Yang
   * We will need to review use of profiles in general in detail in 2.7.
* 591: Identification of the stream when consuming via gNMI Subscribe
   * clarification added in 2.6, take up multiple streams in 2.7

##### Ready for approval
* 593: Review comments on TR547 v3.2 draft 
   * Action: Rochan to approve

##### Ready for Review
* 616 YANG errors in RC and 2.5.0 - tapi-connectivity.yang config-false
   * Reviewer: Rochan 
* 615 Delivery of 2.6... TR-547 and TR-548
* 612 Delivery of 2.6... YANG header information
   * Suggestion to dedicate 2.6 to Andrea
   * Nigel to modify header in all YANG files, and OAS
* 610.1: Clarification regarding the route details that need to be notified, reported upon connections
   * Reviewer: Kishore
* 609: RIA Regular expression constraints are wrong
   * Reviewer: Arturo
   * Reviewer: Rochan 

##### Open
* 611: ODU UUID missing in the Use Case 2b definition
   * Action: Kishore to propose text
* 590: Proto file for tapi-gnmi-streaming
   * Action: Nigel to fix missing "json_name"

##### Moved to 2.7
* 607: Clarification required on Event Notification Rules (tentative)
* 606: Attribute Type for Switch Control need to be corrected from Mandatory to Optional or Conditional (tentative)
* 605 Mandatory Attributes defined across the TAPI Versions needs correction

##### Closed 
* 608: Clarification needed on TAPI Streaming Use Case ST.02
* 592: Confusion on start time in consuming via gNMI Subscribe


