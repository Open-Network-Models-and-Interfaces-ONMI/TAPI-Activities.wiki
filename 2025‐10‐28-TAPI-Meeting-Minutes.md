### Attendees:
* Nigel Davis
* Arturo Mayoral
* Dacian Demeter
* Jonathan Sadler
* Ken Cinque
* Kishore Kumar Kowthalam Gajula 
* Brian Johnson
  
### Pagination (Issue 651) 
* Discussion page ready for review (https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Activities/wiki/2025-Discussion-on-paging-for-TAPI-RESTCONF-GET-APIs)

### ITU-T interest in TAPI 
* not moving TAPI to ITU-T; "leverage TAPI" is the best interpretation 
* might get requirements from ITU-T
* previously some work in ONF when to (or used by?) ITU-T 

### Streaming Test Plan
* Nigel: share location of Ramon's comments
* AM/TIP to review, likely in 2 weeks

### Control Plane Model
* tentative target: TAPI 2.8
* two levels of lower connection (new)
   * logical network connection (multi-hop within CP domain) and the nodal connections supporting it
   * does this break the previous constraint of only one level?
      * needs Ramon's feedback

### Align PM Streaming with OAM Model advancements
* Issue 548: oam-job detect-connection: not clear if this should be oam-job-service
* oam-job is deprecated

### Spotlight and Snapshot Streams
* purpose: allow some data to be sent when otherwise the volume of data would be excessive
* Sportlight - turn on for certain parameters for a short time
   * limited so that the server and/or client does not get overwhelmed
   * use controlled via oam-job
* Snapshot - grab an instance of current values for a limited set of attributes
   * "Current Data" functionality removed in TAPI 2.5
   * if snapshot is scheduled, job lasts until snapshot occurs
* see <document> for modeling
* Other areas for consideration:
   * engineering and cost considerations
   * timed/baseline/delta measurements
   * on change only
   * policy on overload
   * deployable probes
   * adaptive context (adjust on load, etc)
* Intention - provide model fragment and description (start with instantaneous snapshot)
* currently discussed in context of streaming, could also extend to notifications

### Issue 659 - UAS --> counter
* Detected condition vs PM attribute
* Initial thought are PM attribute with possible DC for threshold crossing
* Kishore to attach screenshot to help clarify