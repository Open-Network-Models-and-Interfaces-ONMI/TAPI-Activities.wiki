
### Attendees

* Arturo Mayoral
* Jonathan Sadler
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

### Previous Actions

* Brian: (ongoing) Contact Lyndon about zoom meeting hosts and meeting recording (raised at steering committee meeting; remains open)
* Brian: (completed) Contact Lyndon about contacts listed on OMNI Home Wiki (completed - Wiki updated) 
* All: (ongoing) review current TAPI content on github and prepare suggestions for near term activities and next TAPI release
* All: (ongoing) The following document has references to many documents that were lost prior to the move to the LF. Please check to see if you have any of tehe referred documents stored locally.  
> https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/blob/tapi-team-activities/TAPI-TEAM-ACTIVITIES/Plan/Candidate%2BFeatures%2Bfor%2BFuture%2BReleases%2Bof%2BTAPI%2BSDK%2Band%2BRIA.doc 

### New Actions
* Create a new mailing list and ask members of the google group to join (need to check with LF for standard practices)
* Review new content in TAPI 2.6.0 (diff RIA v3.2 vs v3.1) and compare with https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Activities/wiki/TAPI-Plan
> Build a summary of completed vs pending

### Announcements
* Proposed target for TAPI 2.6.0: Q1/25 (next steps: confirm 2.6.0 content and open for review)
* Kishore and Brian confirmed as TAPI sub-project co-leads
* Kishore, Jonathan and Roshan Wiki admin permissions added


### Items to follow up on
* 2.5.1 does not appear to have release notes
> 2.5.1 was a patch on 2.5.0 - assumption is no content change
> suggestion is to compare RIA 3.0 with 2.1.3, 3.1 with 2.1.3 and then diff the results
> submissions can be seen here: https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/compare/v2.5.0...2.5.1
* Review and clean up the issues list 


### Reminder of last session's topics were mentioned for roadmap planning:  
1. TAPI Availability (session resilience, GR switchover, dropped session recovery mechanism)
2. Mandatory/optional notifications vs streaming
3. Pagination vs streaming
4. Review attribute mandatory/optional declarations in TAPI RIA - include table by use case (to avoid ambiguity when many attributes are set optional due to not being required in all use cases, but are required in a subset
5. Power and temperature are attributes, but fit better as PMs - do we need to have an activity to scrub the RIA again?
6. TTi / LLDP snooping - ensure sufficient information exists to support link discovery
7. Multi-vendor / interdomain links - need to be RO for discovery but RW for manually specified links where protocols don't exist or are not supported
8. Coherent interfaces - in addition to hardware capabilities, there is a need for learning how to configure programmable interfaces






































