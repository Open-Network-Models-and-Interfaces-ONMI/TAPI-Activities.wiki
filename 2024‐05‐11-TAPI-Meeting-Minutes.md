
### Attendees

* Dacian Demeter
* Roshan Joyce
* Gabriele Galimberti
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

### Previous Actions

* Brian: setup meeting with TIP for roadmap discussion (Closed - Discussed with Arturo from TIP. Suggestion made to discuss in the TAPI weekly meeting starting Nov 19)

### New Actions
* Brian: Contact Lyndon about zoom meeting hosts and meeting recording (delayed until roles confirmed in steering committee meeting Nov 12th.
* All: review current TAPI content on github and prepare suggestions for near term activities and next TAPI release
* All: The following document has references to many documents that were lost prior to the move to the LF. Please check to see if you have any of tehe referred documents stored locally.  
> https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/blob/tapi-team-activities/TAPI-TEAM-ACTIVITIES/Plan/Candidate%2BFeatures%2Bfor%2BFuture%2BReleases%2Bof%2BTAPI%2BSDK%2Band%2BRIA.doc 
* Noted: Reminder for host(s) to send reminder for upcoming meetings

### Items to follow up on
* 2.5.1 does not appear to have release notes

### In preparation for Nov 19th roadmap discussion, some topics were mentioned:  
1. TAPI Availability (session resilience, GR switchover, dropped session recovery mechanism)
2. Mandatory/optional notifications vs streaming
3. Pagination vs streaming
4. Review attribute mandatory/optional declarations in TAPI RIA - include table by use case (to avoid ambiguity when many attributes are set optional due to not being required in all use cases, but are required in a subset
5. Power and temperature are attributes, but fit better as PMs - do we need to have an activity to scrub the RIA again?
6. TTi / LLDP snooping - ensure sufficient information exists to support link discovery
7. Multi-vendor / interdomain links - need to be RO for discovery but RW for manually specified links where protocols don't exist or are not supported
8. Coherent interfaces - in addition to hardware capabilities, there is a need for learning how to configure programmable interfaces

### TAPI resource shortcuts
* [OMNI Home](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-home/wiki) (TAPI, xHaul, IISOMI)
* [TAPI Home] https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Home
* [The current activities](https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Activities)
	* [Contributions for Discussions](https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/tree/tapi-team-activities/TAPI-TEAM-ACTIVITIES/Contributions)
	* [Meeting minutes and items under discussion](https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Activities/wiki)
	* [Plan](https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/wiki/TAPI-Plan)
        * [Candidate features] https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/blob/tapi-team-activities/TAPI-TEAM-ACTIVITIES/Plan/Candidate%2BFeatures%2Bfor%2BFuture%2BReleases%2Bof%2BTAPI%2BSDK%2Band%2BRIA.doc 

* [Transport API (TAPI) SDK] https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI + develop branch
* [TAPI Issues] https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/issues