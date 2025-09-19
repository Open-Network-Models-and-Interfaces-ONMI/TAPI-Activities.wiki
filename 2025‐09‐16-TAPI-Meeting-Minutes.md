### Attendees:
* Nigel Davis
* Arturo Mayoral
* Gabriele Galimberti
* Jonathan Sadler
* Ramon Casellas
* Ken Cinque
* Kishore Kumar Kowthalam Gajula 
* Brian Johnson
  
### Topics Discussed:
* no issue updates
* Config false ready to be discussed - request participation from Rochan
* Protobuf (2.5) is ready for review - request participation from Rochan
* reminder to review [Streaming Test document](https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Activities/blob/main/ContributionsForDiscussions/onmi2025.ND.007_StreamingTestPlan-FirstDraft.docx) by Sept 25th

### Physical route (2.1.3, issue 628)
* making progress in dev branch (for TR-547 v1.2)
* some diagrams have very low resolution - Nigel to check if source document exists
* ONF references changed to LF
* adjusted yang folder structure to match TR-547
 
### TIP Update
* operators interested in outcome of pagination and physical route discussions
* streaming test plan comments accepted until next week
   * streaming is considered important for operator deployments
* TIP test plan (wider scope than streaming, including discovery of topology and equipment) 
   * initial version focused on discovery and streaming, subsequent versions for provisioning and advanced topics (connectivity and fault mgmt)
   * for TAPI 2.1.x, 2.5.x may come later (not decided yet)
   * can't share the document yet as TIP policy is to not share drafts
   * individuals can access through the internal TIP repositories
   * if can't access via company subscription, contact Arturo as he may be able to help
* Nigel not sure how to proceed with the automation tool.
   * model could be checked in a static fashion
   * test automation more important with streaming
* TR-547 mandatory vs optional, in a typical network not well tested in the past 
   * possibly build up a library of patterns to check against
* Testing needs to be normative; must be open-source and collaborative 
   * test code can be embedded
   * formulation of validation patterns
   * governance and consideration for scale is important 
      * "approval" of artifacts could possibly be managed in TIP
      * suggestion to start building a set of patterns to get started - even before considering certification / approval
* For new contributions:
   * should set some specific formats + validation language
   * document outputs 
   * build validation code so it can be embedded
* would like to create an ecosystem
   * put some governance in place
   * ensure contributions are scalable
   * need a way to formalize the process
   * with collaboration from other TIP members

 