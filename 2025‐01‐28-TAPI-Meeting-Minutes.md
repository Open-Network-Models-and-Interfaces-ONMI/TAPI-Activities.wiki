
### Attendees

* Arturo Mayoral
* Gabriele Galimberti
* Dacian Demeter
* Ken Cinque (LightRiver)
* Nigel Davis
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

### Previous Actions

* All: (ongoing) review current TAPI content on github and prepare suggestions for near term activities and next TAPI release
> create a new issue for proposed content / activities here: https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/issues
* All: (ongoing) The following document has references to many documents that were lost prior to the move to the LF. Please check to see if you have any of the referred documents stored locally.  
> https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/blob/tapi-team-activities/TAPI-TEAM-ACTIVITIES/Plan/Candidate%2BFeatures%2Bfor%2BFuture%2BReleases%2Bof%2BTAPI%2BSDK%2Band%2BRIA.doc 
* Namespace references in Yaml of TAPI 2.5.1, is missing. Need to find a tool to generate such Yaml files to align between Yang & Yaml.

### New Actions
* For Jonathan and Kishore (see notes below)

### Discussion topics

Welcome Ken from LightRiver
 
#### Reflection on Scott's presentation from previous week
* Connections area stable
* UML is useful for new enahncements
* Tooling is not 100%, sometimes needs tweaking (i.e. UML to yang)
* Might have a challenge with staffing
* Arturo - doesn’t see UML as mandatory
   * UML to Yang tool doesn't allow use of all Yang features (example mandatory attribute specification)
* Priority should be on RIA > Yang
 
#### Mandatory vs optional
* Yang should be loose as different scenarios need different combinations of attributes based on configs
* Device / system in lockstep (update deltas, not reporting everything in all notifications; also should be able to pass ids and query)
    * _**Action**_ for Jonathan to dig into his past
* How to get the RIA reviewed and updated?
 
#### Release info
* Link from TIP  for official TAPI (and other) releases
> https://cdn.mediavalet.com/usva/telecominfraproject/F0YnExHlBU60WgHogyh1_A/XKYYUcuW_UW2ebifhit_xw/Original/TIP_OOPT_MUST-Optical-SDN-Controller-NBI-Technical-Requirements-v2.0%20FINAL-GREEN-ACCESS.pdf
 
* From release 2.4, side branches are created per release. We should start using this to increment for corrections (and possibly increments - TBD) vs the previous practice of stating that a specific aspect of a later release overrides the problematic release (hence using different versions based on section)
 
#### Issues
*  _**Action: Kishore**_ - create issue for specific M/O case and a general issue for M/O which we will edit to add examples
   * Fast pass for 2.6 - pick off obvious / known examples
   * Deeper pass in 2.7
 
* Kishore's observations (_**Action: Kishore**_ raise issues for these)
   * Rule G1:  Why need to raise notifications for local object (performance concern)
   * Use Case ST 0.2: what expected streams need to be supported?
 

 












