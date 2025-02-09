### Attendees

* Arturo Mayoral
* Roshan Joyce
* Jonathan Sadler
* Dacian Demeter
* Ken Cinque
* Nigel Davis
* (intro only) Brian Johnson
+ one unknown (recording does not specify attendees, just the number of attendees)

(minutes produced from recording)

### Previous Actions

* All: (ongoing) review current TAPI content on github and prepare suggestions for near term activities and next TAPI release
> create a new issue for proposed content / activities here: https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/issues
* All: (ongoing) The following document has references to many documents that were lost prior to the move to the LF. Please check to see if you have any of the referred documents stored locally.  
> https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/blob/tapi-team-activities/TAPI-TEAM-ACTIVITIES/Plan/Candidate%2BFeatures%2Bfor%2BFuture%2BReleases%2Bof%2BTAPI%2BSDK%2Band%2BRIA.doc
* Namespace references in Yaml of TAPI 2.5.1, is missing. Need to find a tool to generate such Yaml files to align between Yang & Yaml.


### Discussion topics
#### TIP document for official TAPI (and other) releases
> https://cdn.mediavalet.com/usva/telecominfraproject/F0YnExHlBU60WgHogyh1_A/XKYYUcuW_UW2ebifhit_xw/Original/TIP_OOPT_MUST-Optical-SDN-Controller-NBI-Technical-Requirements-v2.0%20FINAL-GREEN-ACCESS.pdf
* Document mentions 2.5 but not 2.1.3
* Arturo and Nigel agree that both should be listed somewhere, and that one OR the other should be active (i.e. no need to test both active)
* Arturo to discuss with MUST and provide update (to TAPI forum, document update TBD)

#### Tooling
* Concerns about lack of experience with Papyrus (only active participant with experience is Nigel?)
* latest focus was on equipment modeling; maintenance might be feasible
* for new features, we need to decide if we spread knowledge wider (would need volunteers) or drop UML as a primary deliverable
* RIA (TR-547/548) and Yang are the critical deliverables; maintaining existing UML desirable  
    * Manual Yang adjustments are required (such as min/max elements) so existing toolset does not ermove the need to edit Yang anyway
    * possibly maintain UML for visual aspect, but state that the Yang is the official reference
* OAS (swagger) - seems people use this, need to determine the effort to maintain before making a call
* hoping to make a call in the next 2 weeks on level of tooling / deliverables

#### Issues discussed
* #590 - Proto file for gNMI streaming
   * Some unintentional adjustments - Nigel to take Roshan's proposed adjustments to create a proto file for the next release
* #591 - identification of the stream:  agreement with Roshan's recommendation.
* #592 - Ambiguous wording - meant to align with the normal principal of a log sequence number or compacted log stream 
   * should distinguish between the time of the actual event and the time of the log