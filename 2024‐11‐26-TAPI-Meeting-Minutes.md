
### Attendees

* Arturo Mayoral
* Gabriele Galimberti
* Roshan Joyce
* Ramon Casellas
* Esther Le Rouzic
* Italo Busi
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

### Previous Actions

* Brian: (ongoing) Contact Lyndon about zoom meeting hosts and meeting recording (raised at steering committee meeting; remains open) 
* All: (ongoing) review current TAPI content on github and prepare suggestions for near term activities and next TAPI release
* All: (ongoing) The following document has references to many documents that were lost prior to the move to the LF. Please check to see if you have any of tehe referred documents stored locally.  
> https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/blob/tapi-team-activities/TAPI-TEAM-ACTIVITIES/Plan/Candidate%2BFeatures%2Bfor%2BFuture%2BReleases%2Bof%2BTAPI%2BSDK%2Band%2BRIA.doc 
* Create a new mailing list and ask members of the google group to join (need to check with LF for standard practices)
* Review new content in TAPI 2.6.0 (diff RIA v3.2 vs v3.1) and compare with https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Activities/wiki/TAPI-Plan
> Build a summary of completed vs pending
* Review and clean up the issues list 

### New Actions
* Capture 2.5.1 delta (compare RIA 3.0 with 2.1.3, 3.1 with 2.1.3 and then diff the results)

### Announcements
* Proposed target for TAPI 2.6.0: Q1/25 (next steps: confirm 2.6.0 content and open for review)

### Discussion topics
1.  2.6.0 Completed content - some progress but not yet complete
2. Decouple PCE from provisioning (Ramon + Arturo)
   * GMPY as PCE - wrap with TAPI
   * Compute path as service (return SIP/NEP based route)
       * i.e. request to return all valid paths (Kishore)
   * Could be used in planning tools
   * With hierarchical PCE, could request paths for multiple segments and assemble into a provisioning plan (per hop resource allocation)
   * For GMPLS -request path, response includes label (Gabriele)
3. UC14c - concern about scale issues with notifications related to path objects? (Kishore)
   * UC 14x is about notification of objects
   * UC14c is about notification of paths/pathsets so that controllers can use these as routing constraints
   * Path objects are assumed to be created via requests to path computation (explicit or implicit via connectivity service creation), and not  learned from in-network controllers
   * Lifecycle: Paths/pathsets should have explicit delete operation but this is not explicitly available
4. UC0c1 (draft) - retreival of physical route (Kishore)
   * Purpose: why needed when route is available?
   * Need deeper physical relationship for fault correlation
5. TR-248 Need clarification on ST0.1 to ST0.3 (Kishore)
   * ST0.1: Is WebSocket the only transport mechanism allowed? streams should be agnostic to transport mechanism.
   * ST0.2: Stream types should be defined in TR-247 but TR-247 says stream types should be defined in TR-248








