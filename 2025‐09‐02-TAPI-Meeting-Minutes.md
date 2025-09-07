### Attendees:
* Nigel Davis
* Roshan Joyce
* Dacian Demeter
* Arturo Mayoral
* Gabriele Galimberti
* Jonathan Sadler
* Ramon Casellas
* Ken Cinque
* Aydin Jafari (PHD student Berlin)
* Kishore Kumar Kowthalam Gajula 
* Brian Johnson
  
### Topics Discussed:
* Notifications for minutes
  * Brian to check if people can subscribe (result: GitHub does not have page subscriptions)
  * Alternatively, minute taker to send a message when minutes have been entered
* no issue updates to discuss
* Increment on 2.1.3
   * Can't use 2.1.4 as this has been previously used
   * using 2.1.3.x is logical, but 4 term release numbers haven't been used previously
   * Arturo believes using 2.1.5 would be OK with TIP
   * Need to review 2.1.4 changes. State clearly if 2.1.5 is 2.1.3 + 2.1.4 + increment or just 2.1.3 + increment 
   * We should treat as 2.1.x in documentation
* Nigel presented plans for 2.7 work items described in issues 620, 622, 628 and 619 (2.7 item tracker numbers 15, 22, 63 and 65 respectively)
   * https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Activities/blob/main/ContributionsForDiscussions/onmi2025.ND.008_WorkProposals.pptx
* Brief discussion on mapping ASON control plane (CP logical) to TAPI (physical)
   * as a branch in the hierarchy or more tightly coupled?
   * aggregation included?
   * could be started in 2.7


### Walkthrough of streaming test plan draft 
* [Streaming Test document](https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Activities/blob/main/ContributionsForDiscussions/onmi2025.ND.007_StreamingTestPlan-FirstDraft.docx)
* request to review offline and provide comments by 09/16
* streaming test intention
   * assumes RESTCONF has been tested (including variations in config / state of network under management) 
   * checks collection of data via streaming (compacted + streamed data) = RESTCONF GET
      * assumes network is stable and quiet for initial phase to remove race conditions
      * initial network config TBD - likely a few ROADM nodes
   * therefore no statement on correctness of data, just sameness of data as compared to RESTCONF
* TIP target - draft end of September, final end of October

 


