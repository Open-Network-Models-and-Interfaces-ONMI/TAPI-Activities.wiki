### Attendees

* Nigel Davis
* Dacian Demeter
* Gabriele Galimberti
* Ken Cinque
* Stephen Shew
* Kishore Kumar Kowthalam Gajula 
* Brian Johnson

### Release 2.7
* Check-in on status - no significant updates

### Issue 647 - TAPI Namespaces
* Kishore seeking clarification how to interpret the Yaml and Yang files to identify the namespaces
* Kishore to setup a meeting with Nigel off-line 

### LLDP functionality
* Brian polled the group to see if LLDP is known to be used that the LAG level
   * When at the LAG level, some router implementations transmit over one LAG member, the TLVs for each member
   * from a snooping perspective, this looks like the L1 port is changing mate ports each 30 seconds
* The group seemed to agree that this is not common but recommended that the limitation be stated that only per interface LLDP is supported
* To resolve the issue, there are three options:
   * disable LAG LLDP on the router.
   * disable LLDP snooping on the optical device
   * disable advertising LLDP snooped data in the lower controller
* the second option seems to be preferred

### TAPI / iETF linkage
* Options for the shared reference discussed
  * assumption is that we have a coherent interface with optical attributes plus packet layers such as PCS + MAC Ethernet, LAG, and IP layers
  * somewhere in the physical to IP, there needs to be a vertical relationship, between layers or within a layer 
  * two possibilities discussed:
     * a relationship between distinct contexts - such as Ethernet and Optical, IP and Ethernet
     * an overlapping (common) entity - i.e. iETF and TAPI discover and represent the same layer and hence the shared reference is the id of that entity
         * if this were the case, it would be critical that the common entity have the same attributes and access permissions


