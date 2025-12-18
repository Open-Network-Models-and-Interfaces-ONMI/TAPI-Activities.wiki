### Attendees
* Nigel Davis
* Jia Qian
* Alfredo Gonzalez (partial)
* Sanwei Yang
* Qian Jia
* Ken Cinque
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

### Upcoming meetings
* Holiday break: Dec 23rd and Dec 30th

### Pagination
* TR-547 updated in R2.5.2
* Roshan reviewed offline
* But...
   * the solution forces a session
   * There is a challenge with numbering
   * Nigel added query style "request after" removing the need for sequence numbers
   * https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Documentation/pull/4

### Release Content Updates
* 2.1.5 yang ready for pull request
* 2.5.2 yang in pull request, yang tree to be added
* R2.7 content separated from above - proposed delay to end of February

### Alignment of CPI between TAPI and ITU-T SG15 Q12
* Preliminary proposal to consider for TAPI 2.8, tentatively Fall 2026
* Nigel walked through the model previously prepared in the context of TAPI

#### Next steps
* Add boundary resource identifier as a control plane logical equivalent to the physical port at the edge of the control plane domain
* new diagrams for collapsed logical layers
* Add use case numbers for CRUD in RIA
   * consider appropriate granularity to achieve balance between targeted cases vs too many use cases
* April ITT meeting presentation for awareness (ZTE and ND)
   * present in G.7711 format for better reception by operators
   * material needs to be submitted at the beginning of April
   * internal review mid March
* population of use cases post April
* Phase 1: regens external to path
* Phase 2: regens internal to path

#### technical notes
* SNP - subnetwork point
* SNPP - subnetwork point pool
* SNPP Link - logical routing link
   * three levels in model
      1. aligned to physical capacity
      2. partitioned physical capacity
      3. composed partitions
   * L0 example: compose a set of slices of spectrum across multiple ROADM degrees
   * L1 example: compose a set of ODU timeslots across multiple OTU ports 
* The CP connection references a Path set, not a lower connection
* Connectivity service (call) references the CP connection
* Uses existing TAPI constructs plus additional attributes and relationships (such as relationships from CP to DP)
* Can collapse layers of SNPP links if partitions and/or compositions are not required
* Can collapse SNPP links to top connections of physical topology if CP ~ DP
* SIP (blue oval) --> add label ; add boundary resource identifier as CP equivalent to physical SIP
* CSEP (green oval)







