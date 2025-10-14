### Attendees:
* Nigel Davis
* Ken Cinque
* Kishore Kumar Kowthalam Gajula 
* Brian Johnson
  
### New/Updated Issues:
* Kishore created 655 - brownfield discovery, connectivity service vs connection 
   * part 1: some mandatory fields cannot be mandatory for discovered services
   * part 2: some attributes are on connectivity service (including state)
       * does connectivity service have to be created?
       * client should reference connection for "live" information such as state
   * part 3: if the system has a recorded intent, then it can be used for the connectivity service; if not then we shouldn't fabricate the connectivity service from the connection. For example, for a route ABCD we don't know if that was an explicit route, if there were routing constraints or the network was free to chose an unconstrained route. The higher controller can match up connections to client system knowledge and "adopt" the connection, or even choose to adopt the connection as is. That would be the responsibility of the client system though 

### Reviewed Control Plane Model (issue 657 created for Bell inquiries)
* link abstraction, Path, path set representation
* need to model bonding + subdividing capacity 
* walked through diagrams - too much detail to capture here

### Reviewed iETF to TAPI model linkage
* RFC8345 endpoint ~ TAPI NEP
* need hierarchical + peer references
* reviewed diagram

### Streaming test plan
* Nigel updating based on comments received - looking to review updates with Ramon

### Streaming strategy inconsistent 
* 2.1.3 uses "fixes" whereas 2.5.x uses "patches". Should pick one and make consistent 

### PM queries
* TR-547 3.2.9.5.1 (detected-condition-name) - comment states PM_UAS is a yang entity --> which yang?
* TR-547 table 32 (ODU CSEP) - client to be provided by server but parent is mandatory from client. Does this make sense? "server" is likely a typo.
 
 