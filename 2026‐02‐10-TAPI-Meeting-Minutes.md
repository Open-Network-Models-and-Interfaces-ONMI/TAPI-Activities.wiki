### Attendees
* Nigel Davis
* Dacian Demeter
* Arturo Mayoral
* Roshan Joyce
* Ken Cinque
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

### Upcoming dates
* April 13-17th : ITU-T SG15 - Questions 12 and 14 meeting (London)
  * Co-hosted by Nigel!
  * should look to promote ASON control plane in TAPI

### Release Plans
* TAPI 2.7 will supersede TAPI 2.6; once 2.7 exists, we will not prop from pre-2.6 to 2.6 nor backprop from 2.7 to 2.6
  * Tentative date: mid summer / end of Q2 2026

#### Tentative 2.7 feature list
* Prop config false fix
  * Take the 2.5.2 fix and apply to 2.7
* Snapshot stream
  * Provides method to acquire live data (current counts, power measures, delay etc.) from one or more points now or at some predefined time via oam-job creation. The job provides control etc.
  * This is well progressed
* ASON control plane use case(s)
  * Uses existing TAPI model to represent the ASON control plane abstraction in the same view as the existing abstraction, i.e., two views in one context (as was provided by TMF814)
  * This is being progressed with ZTE in ITU-T
* Linkage between TAPI and IETF models
  * Allows for various alternative multi-controller architectures where IP is carried via photonic solutions, e.g., plugs in routers, where TAPI is used to represent L0/L1 and IETF is used to represent L3 and where the layers clearly need to be related
  * This is well progressed
* ZR/ZR+ support (or improved support pending above)
  * Modelling for plugs in routers and other application of ZR/ZR+
  * Progressing based upon previously uncompleted work
* Streaming approach applied to notifications
  * Notification mechanism provides several notifications per change. This is considered inefficient. This work item is to determine whether the number of notifications can be reduced by following the streaming approach
* Path computation / service merging
  * Initial rationalization of these two overlapping capabilities
  * Correction to Link creation to use connectivity service (superseding the 2.6 feature which incorrectly directly created the Link)
* LLDP snooping / OTU TTI
* Protobuf stream – OAM alignment
  * PM protobuf stream does not quite line up with the most recent OAM advancements. This work item corrects the minor issues.
* Action: check above with Arturo
 
### ZR/ZR+
* should include 100GZR - both 100GE and OTU4 service rates
* can be used in both client role and line role

### DSR layer-protocol-qualifiers for rates above 400G Ethernet rates are missing 
* notably 800GE and 1600GE

### iETF / TAPI linkage
* controller has to ratify between iETF and TAPI
* depending on the method chosen:
  * the overlap could be as little as an common object id for correlation
  * there could be a significant set of common attributes reported. In this case, the controller will have to choose/merge hopefully aligned but potentially conflicting data
* MANTRA proposals:
  * Proposal 1: both iETF and TAPI manage the router. Both methods above could be in play
  * Proposal 2: TAPI is restricted to managing from the entry point to the ROADM. This would require connectivity between router and ROADM to be specified, which could happen at different layers depending on interface type

### NTT / ASON
* Nigel had offline discussion with ZTE
* Nigel to update diagrams and present next week (expected to be small improvements, not significant changes)

