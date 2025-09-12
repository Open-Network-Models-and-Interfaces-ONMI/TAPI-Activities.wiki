### Attendees:
* Nigel Davis
* Roshan Joyce
* Arturo Mayoral
* Gabriele Galimberti
* Jonathan Sadler
* Ramon Casellas
* Kishore Kumar Kowthalam Gajula 
* Brian Johnson
  
### Topics Discussed:
* no issue updates other than Pagination (special topic below)
* Mapping ASON control plane (CP logical) to TAPI (physical)
   * could be started in 2.7 - scope it in the next few weeks
   * hopefully just a documentation exercise plus a few small changes
* Conditional vs optional - Kishore to create an issue
   * better to report partial without mandatory attributes than to populate with default values
* 2.7 - "TAPI Redundancy" feature looking for a new owner
* Config false to be discussed next week
* reminder to review [Streaming Test document](https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Activities/blob/main/ContributionsForDiscussions/onmi2025.ND.007_StreamingTestPlan-FirstDraft.docx) by Sept 16th

### Pagination in TR547 (Rochan and Ramon)
* Issue 651 - Roshan did a study of [draft‑ietf‑netconf‑list‑pagination](https://datatracker.ietf.org/doc/draft-ietf-netconf-list-pagination/) and [draft‑ietf‑netconf‑list‑pagination‑rc‑08](https://datatracker.ietf.org/doc/draft-ietf-netconf-list-pagination-rc/).

   * Captured some thoughts and ideas into [onmi2025.RJ.001_TAPI_pagination.pptx](https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Activities/blob/main/ContributionsForDiscussions/onmi2025.RJ.001_TAPI_pagination.pptx)
* Related use cases: 0a, 0b, 0c, 4b, 17a
* device access-port uuids missing from mandatory list 
* Problems
   * Sync time - too many calls
   * Recovery from comms issue --> client has to track progress
   * Reconciling changes that happen during sync
* Reviewed summary of draft-ietf-netconf-list-pagination
   * does not add support for changes during retrievals
      * therefore need to reconcile with notifications 
* sort order, who maintains it, client visibility of it, how to reference where the next page starts, etc are open points of debate
   * any form of reference could have been deleted or had objects inserted/removed breaking continuity of multiple pages
* need to minimize loss of context based on simultaneous change
 
### Nigel provided an update on work items
* Updates to 2.1.3 to be done in 2.1.5
* Updates to 2.5.x to be done in 2.5.2
* Topics discussed include Protobuf (2.5), physical route (2.1.3), string restrictions, Modeling of control plane (brief) 
   * See notes here: https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Activities/blob/main/ContributionsForDiscussions/onmi2025.ND.009_WorkProposalsUpdates.pptx

