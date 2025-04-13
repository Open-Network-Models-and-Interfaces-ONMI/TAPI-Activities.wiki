
### Attendees

* Nigel Davis
* Gabriele Galimberti
* Dacian Demeter
* Jonathan Sadler
* Arturo Mayoral
* Ken Cinque
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

### 2.6 Delivery

* Follow-up
   * Blog? (was written prev for 2.4 but not delivered) - can be done post release
          * Action for next week - check 2.5 blog to update for 2.6?
   * Action Nigel: start parallel release branch for patches
   * Action Brian: update the TAPI release diagram on the TAPI home page  
  
### TAPI 2.7 Planning
  * Brian mentioned that work on LLDP snooping has been started
  * Nigel reviewed content list - no suggested changes or new assignees
  * Nigel walked through several items including:
     * Config statements
 #### Config statements
           * Main challenge is that the same branch in the yang tree has varying degrees of applicability and control based on use case (could be as subtle as layer rate instance within a use case)
           * Yang does not like to have a config false branch reference a config true leaf
           * Solution alternatives: 
                   * intent approach: parallel read-only and read-write structures
                   * direct approach: as currently used for Link properties
                   * see modeling boundaries draft
                   * is there an option for service profiles or something similar?
           * Research item: seek out potential mechanism to constrain yang model - something more formal /  more integrity than a use case based tables in a document like TR-547

  * Action: Brian (completed) - create issue about standardizing a way to communicate proprietary information or for handling of cases not explicitly mentioned in the TAPI RIA.

