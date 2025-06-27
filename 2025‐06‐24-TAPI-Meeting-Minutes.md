### Attendees

* Nigel Davis
* Arturo Mayoral
* Dacian Demeter
* Gabriele Galimberti
* Ken Cinque
* Brian Johnson

*** July 1st meeting cancelled due to holidays *** 

### Release 2.7
* Check-in on status - no significant updates

### Issue 648 - Transient status missing?
* Recent add of "FLEETING" - simultaneous raise and clear
* ACTIVE_WITH_NO_SPECIFIC_CLEAR
   * raised with this state by the server when there is no clear trigger for clearing (ed: lame)
* TRANSIENT replaced by the two states above in 2.5
   * because "stateless with no clear" is ambiguous 

### Issue 651 Pagination
* Pagination for large JSON response --> draft in iETF
* the current TAPI solution sales (for node, device, connection, connectivity service)
   * get list, iterate over entities in response = lots of manageable responses
   * known example
      * 3k nodes
      * 5k devices
      * 473k access ports --> 9 hrs (should be returned with device not as separate gets)

### Streaming test plan
* need to identify areas to prioritize (with TIP feedback)
* automation required to be effective - wider discussion topic than just TAPI
* potential open-source project?