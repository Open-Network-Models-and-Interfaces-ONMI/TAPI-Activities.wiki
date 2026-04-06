### Attendees
* Nigel Davis
* Ken Cinque
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

[Meeting recording](https://zoom-lfx.platform.linuxfoundation.org/meeting/93452173395?password=985233ee-c9c6-4bd1-bb54-5b2a5acd622c)

### Upcoming activities
* April 13-17th : ITU-T SG15 - Questions 12 and 14 meeting (London)
  * Co-hosted by Nigel!

### ASON control plane
* Control plane sketches to bee used as a basis for the TR-547 updates for TAPI 2.7 can be found at 
  * [TAPI-Activities/ContributionsForDiscussions/onmi2026.ND.003_AsonAstnControlPlaneRiaSketch.docx at main · Open-Network-Models-and-Interfaces-ONMI/TAPI-Activities](https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Activities/blob/main/ContributionsForDiscussions/onmi2026.ND.003_AsonAstnControlPlaneRiaSketch.docx). 
 
### Alarms on a CEP without a connections
* Is that allowed? Does it make sense?
* Often the CEP will not exist without the related connection
* There can be meaningful alarms or meaningful conditions on an unterminated or unconnected CEP in some cases, such as for a loopback.
* Should not have an alarm on a CEP without the CEP instantiated
* Action: Kishore to create an issue to clarify CEP instantiation in TR.547, which is not clear about CEP creation without a connection
  * Suggested text: "_If there is a situation where an unterminated, unconnected CEP can have associated with it, a meaningful alarm, then that CEP should be instantiated with no connection and no full termination, and the alarm should be reported. If there are no cases when there are alarms, PMs, etc of interest, then the CEP should not be created_"

### ZR/ZR+ 
* Links for material can be found in the publicly available slides that Nigel presented at IETF 125:
  * [slides-125-ccamp-wdm-pluggable-modelling-00](https://datatracker.ietf.org/meeting/125/materials/slides-125-ccamp-wdm-pluggable-modelling-00).
* Kishore concerned that having both optical controller and router controller discover the plug and the router (as per TIP MANTRA Proposal 1 – Dual SBI management of IPoDWDM routers), then the hierarchical controller will get duplicates and have to ratify the duplication and handle any inconsistencies.
  * previous working groups struggled over this too
  * Makes sense for the optical controller to manage the plug as it is the head end of the optical signal
* Action: Nigel to produce draft of the backend model for presentation to TIP
* Action: Roshan to prepare front end model proposal for discussion

### Previous open actions
* TAPI 2.5.2 
   * Action Brian: update wiki pages and release diagrams 
   * Action Brian: announcement on TST and TAPI receiver lists (but not LF newsletter)
* Check Andre's slide pack to see if nested protection is covered.

### Future topics
* Active path reporting for control plane


