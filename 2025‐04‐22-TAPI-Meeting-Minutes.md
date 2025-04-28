### Attendees

* Nigel Davis
* Arturo Mayoral
* Dacian Demeter
* Jonathan Sadler
* Ronald Zavaleta
* Ken Cinque
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

### General
* TIP is now explicitly mentioning 2.1.3 and 2.5 as recommended releases (correction to previous documentation)

### Releases
* release diagram update in-progress - spurred discussion on handling of dot releases

#### Future branch handling
* Suggestion by Arturo: fixes made to previous releases only prop to the latest (main stream) skipping double dot releases in between to reduce effort
    * not a hard rule. on a case by case basis can decide to prop to double dot releases of intermediate releases
* Creating "fixes" stream
    * team only knows how to create a branch based on current datestamp - should learn to create branches on previous datestamp 
    * Arturo to ask TIP if creating double dot releases on demand is OK

#### Physical Route (Telia) (TIP)
* Draft exist in 2.4, needs to have status elevated
* Desire to include in 2.1.3, likely use 2.1.4
* Work started in 2.1.4 - suggestion is to take the draft from 2.4 and use in 2.1.4
* Question: anything else to include in 2.1.4?
* Arturo to provide follow-up on project status

#### Link Creation and Modification via connectivity-service
* Nigel testing the water to see if we want to proceed in this direction - initial response is positive
* Attributes were (are) read only
* Connectivity-service leads to connection which seeds link creation
* discussed two concrete examples:
   * ODU link over non-visible OTU terminating network
   * "physical" link between layer 1 non-OTN ports where there is a lack of protocols to discover topology
* A number of other items mentioned as "under consideration for potential interactions"
* Nigel to continue evolving the proposal

#### Kishore seeking purpose of POST without GET and Delete
* _**/data/tapi-common:context/tapi-notification:notification-context/notif-subscription={uuid}/subscription-filter**_
   * in 2.1.3 we have GET,PUT,POST,DELETE API
   * in 2.5 we have only POST API. 
* Wanted to understand what is the purpose of POST API, if we do not have GET and DELETE to retrieve it.




 
