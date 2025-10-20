### Attendees:
* Nigel Davis
* Ramon Casellas
* Arturo Mayoral
* Dacian Demeter
* Kishore Kumar Kowthalam Gajula 
* Brian Johnson
  
### Gauge interest for an ITU contribution related to the use and mapping of TAPI on the SDN architecture 

### ITU proposing TAPI as an interface option for G.7702 (Control Plane Interface)
* Mapping of key concepts, architecture, functions or applicable interface
* Suggestion is an appendix for an example interface
* Architecture, functions and model seem well aligned at a high level - Rooted in ASON / ONF 
* Indications exist that operators think this a good direction
* Note: a gap analysis between ITU and TAPI is valuable in itself
* Some work already underway in TAPI. Could be significant additional effort

### Issue 655 – refresh of lack of intent on discovered services / mandatory fields can’t be honoured
* In past discussed documenting in RIA: mandatory by context/feature
* Not using “when” clause of Yang – can this help? Would be better to capture in “code” artifact
   * Challenge: sometimes “when” refers to whether device can support 
* Action: Kishore to capture various scenarios, present in upcoming meeting
* Action: consider "when" statements in Yang per feature; or other mechanism to capture in code artifact vs RIA
* (automated) tests could take advantage of conditional statements for compliance

### 2.1.3 vs 2.5.x 
* 2.1.3 presents increments as a full release
* 2.5.x present increments as patches
* To take a release, setting a TAG should provide all artifacts (i.e. should not have to patch)
* Patches can exist to fix bugs, but should not be used to add functionality.

### ONF -->  LF 
* Update files as they are changed vs update all? (better to be updated as a package)
* Namespace
   * Using LF as namespace gives credit to LF support
   * Retaining ONF is easier and backward compatible
   * No evidence at this time that using ONF is illegal
   * Proposal: leave namespace as ONF, update organization to LF

### Config false
* Some pyang errors highlighted 
* 2.5.x will be updated “properly”? not the same as 2.6 ???

### Control plane
* Multiple levels of lower connection – RIA says one lower connection per upper connection, will control plane break this?

### Streaming test plan 
* Ramon’s comments reviewed
