### Attendees

* Nigel Davis
* Gabriele Galimberti
* Dacian Demeter
* Ramon Casellas
* Jonathan Sadler
* Ken Cinque
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

### Previous Actions
* All: (ongoing) review current TAPI content on github and prepare suggestions for near term activities and next TAPI release
   * create a new issue for proposed content / activities here: https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/issues
* All: (ongoing) The following document has references to many documents that were lost prior to the move to the LF. Please check to see if you have any of the referred documents stored locally.  
   * https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/blob/tapi-team-activities/TAPI-TEAM-ACTIVITIES/Plan/Candidate%2BFeatures%2Bfor%2BFuture%2BReleases%2Bof%2BTAPI%2BSDK%2Band%2BRIA.doc
* TIP Document to be updated to reflect 2.1.3 and 2.5 are current supported versions but are exclusive (one or the other active per deployment)
* Nigel / Arturo volunteered to try Yang --> OAS (aka Swagger) and report back to the team
### Discussion topics

#### 2.6 Delivery
* Timeline
   * Submitted to TST on March 21st - 2 week review period now active

* Follow-up
   * Blog? (was written prev for 2.4 but not delivered) - can be done post release
          * Action for next week - check 2.5 blog to update for 2.6?
   * start parallel release branch for patches

#### 2.7 Content Discussion
* General
   * All features and enhancements should start with business scenarios and/or use cases along with requirements. 
      * These may initially be lightweight and be developed as the solution is developed
   * For a feature/enhancement to be completed, the necessary UML, Yang, RIA etc. changes/additions must be provided by the team. 
   * Where a feature is being delivered over multiple releases, it is an option to deliver draft Use Cases and model in the first one or two release(s).
   * Effort should be made to achieve backward compatibility with previous releases.

* Ramon - emphasized that quality and completeness of existing use cases should continue to be a focus; suggested review of RIA
   * RESTCONF has a request for pagination for GETs (https://datatracker.ietf.org/doc/draft-ietf-netconf-list-pagination-rc/)
   * use 2.7 as a period of experimentation
   * (aside: need to build whole list and Marshal prior to responding with first page; how long to maintain the cached list waiting for next GET?)
   * Action: Ramon to add a 2.7 issue for pagination 
   * Raised the point that there are Yang errors around config setting; plus RO vs RW  (Nigel fixed many but not all in 2.6) 
        * Consider read path vs config path in yang?  Still won't handle the case where under one POST some service types support config of an attribute but for others it's not writable
        * should entertain deprecations in new releases?

* Dacian - stated desire for LLDP snooping, OTU TTi and TAPI availability mechanism 

* Security
   * Jonathan has material - request to review on call(s) in a few weeks

* Nigel presented a list which is the amalgam of previously discussed and/or captured in various places
1. Temporal model
2. Connectivity Service and path computation service advancements (multiple alternatives, deep computations, rebalancing, including preparation for specific work beyond 2.7
3. SIP/NEP capability model - capability model exists - two methods, should unify 
4. Expand on complex digital payload mappings (modular diagrams)
5. Pluggable use cases (considering IETF work)
6. More on 3R scenarios
7. IETF-TAPI model linkage
8. Problem management (IETF work)
9. Align PM streaming with OAM model advancements
10. Spotlight/snapshot stream
11. Same value suppression stream
12. Optical impairment alignment with IETF (compatibility issue needs to be handled)
13. Power along a connection
14. OAM review and refinement
15. Config false issues and development of YANG profiling methods
16. Remove all RPCs
17. Improved documentation on POST and DELETE
18. All properties conditional
19. Security
20. RIA improvements (monolith)
21. Use case numbering elsewhere
22. Multiple context
23. Multi-band management extensions
24. Correlation of events
25. Streaming and YANG push
26. Description in YANG/UML not good in many places
27. Lifecycle dependencies and aggregations
28. Admin state for physical
29. State propagation
30. Where to report what (state should be separate stream v delta stream v )
31. Use streaming strategy for notification reporting (existing issue)
32. Manual switch operation
33. Generalized task (from OAM job)
34. All properties conditional
35. Path computation/connectivity computation enhancements
36. Spec model enhancements and development of spec language (with IETF)
37. UNI modelling
38. IETF Equipment assessment
39. IETF Topology assessment
40. Refinement of intent modelling
41. Profiles and templates review and refinement
42. Equipment intent
43. Intent lifecycle and improvements to initialization values
44. Linking intent and actual for presentation
45. Requirements and use cases wrt compliance assessment
46. Validate that the node-device relationship provides the opportunity for n:m.
47. Modelling equipment removal when equipment is supporting services.
48. Dealing with network growth, reconfiguration and equipment type transition
49. Get Ethernet model from MEF
50. Deprecation strategy
51. Topology discovery… LLDP and TTI
52. TAPI availability mechanism… GR

