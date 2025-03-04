### Attendees

* Nigel Davis
* Gabriele Galimberti
* Roshan Joyce
* Jonathan Sadler
* Dacian Demeter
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
* Proposal:
   * skip the tooling to move Release Candidate to Formal Release
   * if modifications are needed, manually update yang, RIA and OAS - hence only make must have changes

* Timeline
   * Changes done by March 1st (now Mar 8th)
   * Review specific issues on March 4th (continue on Mar 11th) and in full March 11
   * Submit to TST on March 14th to start 2 week review period

* Content (from https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/issues) 
   * Confirmed (open)
      * 611: ODU UUID missing in the Use Case 2b definition
      * 610.1: Clarification regarding the route details that need to be notified, reported upon connections
      * 609: RIA Regular expression constraints are wrong
      * 604: Does tapi-topology:link object need any RW attributes to support UC 18a/b?
      * 594 Some deprecated or non-described fields are made mandatory in Yang
   * Confirmed (complete and reviewed) 
      * 603: Introduction of OTSiMCA lpq for Connectivity Services need more clarification in TR547 v3.2 to keep backward compatibility
      * 593: Review comments on TR547 v3.2 draft 
   * Needs Confirmation
      * 592: Confusion on start time in consuming via gNMI Subscribe
      * 591: Identification of the stream when consuming via gNMI Subscribe
      * 590: Proto file for tapi-gnmi-streaming 
* Moved to 2.7
   * 607: Clarification required on Event Notification Rules (tentative)
   * 606: Attribute Type for Switch Control need to be corrected from Mandatory to Optional or Conditional (tentative)
   * 605 Mandatory Attributes defined across the TAPI Versions needs correction

* Follow-up
   * Blog? (was written prev for 2.4 but not delivered) - can be done post release
   * start parallel release branch for patches

* Actions:
   * Need to ask TST if LF will publish / advertise the new release (not expecting LF to do this)




