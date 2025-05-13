### Attendees

* Nigel Davis
* Arturo Mayoral
* Dacian Demeter
* Roshan Joyce
* Ramon Casellas
* Jonathan Sadler
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

### Update on OIF 
* OIF to focus on interfaces (800G, 1600G, etc)
* OIF Networking group had been good for TAPI, compliance test, proof of concept
   * may need to leverage TIP for POC
* should consider preservation of artifacts
   * interop results 
   * note: published docs should remain available

### Link Update (use Connectivity Service to create links)
* refresh on strategy for new audience
* link names - should differentiate between sourced from client or server
* RPC - suggestion to use for declaring intent for existing connection (note UC 3h created for this)
   * Note: RPC considered old / unmaintained
* who generates UUID? Client or controller? (ed: why would this be different than for connectivity services?)
* Ramon suggested limiting intent to 1:1 with connection
* link is more important than connection. Link has attributes for routing.
* need to consider link intent in the middle of the layer stack
   * could have been lowest visible layer (typical use case) but then learned new lower layer via expanded scope of control
   * should this be allowed as a new add in middle - likely not required
   * intent / connection need to fold into the same entities as those generated via supporting entities if they match
       * otherwise need a way to flag conflict

### Config false
* Action: Nigel, Roshan, Ramon to setup offline discussion
* Abbreviated notes - see recording
   * structure in connections at the heart of the issue
   * majority of the model is and should be false 
   * debate on two trees (get and config) vs parallel branches coupled at the right level
   * there is a challenge wrt removal as current usage is not well known - likely needs a deprecation period and notification

### Release 2.7
* TIP feedback pending
* operator feedback expected in about 2 weeks

### New issue
* 629 Simultaneous computation of multiple diverse connectivity-services
* requested by Bell Canada
* initial request for two diverse services to support out of domain 1+1 protection
* should consider other patterns (see issue comments)
