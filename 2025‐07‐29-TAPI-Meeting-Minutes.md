### Attendees

* Nigel Davis
* Dacian Demeter
* Gabriele Galimberti
* Ken Cinque
* Ramon Casellas
* Roshan Joyce
* Jonathan Sadler
* Kishore Kumar Kowthalam Gajula 
* Brian Johnson

### Release 2.7
* iETF equipment model
   * this will be a topic at the iETF meetings next week
       * watch future minutes for an update 
   * ~ 20 properties not in iETF
   * no general concept like SEP

### Issue 647 - TAPI Namespaces
* Kishore asked his teams to review TAPI yang namespace to RFC
* no current action - will follow-up is any feedback is received
* Aside: could a namespace change result in backward incompatibility?

### iETF - Pluggable Attributes
* CMIS attributes missing in iETF
   * need to check is also missing in TAPI model
* CMIS - openConfif (see TAPI issue 639: Relationship between TAPI, IETF, OC and OIF CMIS
* RFC 8345 - A YANG Data Model for Network Topologies
   * topology model shortfall
* Equipment capability model in iETF (IVY)
   * looking for alignment with TAPI
   * reports slots = equipment --> trying to get this undone

### bulk path computation (for Telefonica, raised by Ramon)
* related to Issue 629
* Needs options for routes between domains
* Context is multiple routes in a service, not multiple services 
* includes separate endpoints (one use case could be optical transport for n:m LAG)
* need to capture macro use cases
* provide multiple routing options --> let higher system choose

### Streaming Testing
* reminder for context: testing "sameness" between stream (compacted + updates) = RESTCONF GET 
   * as opposed to testing validity of data
* GET alarms is not mandatory - check active alarms between TAPI stream with controller  
* critical for validation tool to be free, get community contributions for tests
* Arturo suggests peer reviewing tests to check compliance to TR-547 (i.e. be careful of only meeting vendor compliance)
* looking to migrate docs to machine terminology (vs human language)
   * maybe AI can help
   * result could be that TR-547 can be better used for generating testcases


      