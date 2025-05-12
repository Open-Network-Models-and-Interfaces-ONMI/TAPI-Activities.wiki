### Attendees

* Nigel Davis
* Arturo Mayoral
* Dacian Demeter
* Roshan Joyce
* Ramon Casellas
* Ken Cinque
* Brian Johnson

### Release handling
* release diagram update in-progress - spurred discussion on handling of dot releases
* aim for 2 major approved releases (TIP) 
   * vendors and operators can support other versions (via collaboration)
* allow for fixes on formal releases, prop to latest (open) release
backporting (i.e. 2.4 --> 2.1.4) allowed but should be targeted and limited

### Release 2.7
* Nigel walked through [FeaturesAndWorkFor2.7.xlsx](https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Activities/blob/main/ContributionsForDiscussions/FeaturesAndWorkFor2.7.xlsx) - too much to capture here, see recording via https://zoom-lfx.platform.linuxfoundation.org/meetings/onmi-project?view=week
* plan for 1 week offline review (after TIP feedback?)
* team should provide feedback (via issues) for final list before next week
* send to TIP after next week's call

### Physical Route (Telia) (TIP) - update
* Draft exist in 2.4, needs to have status elevated
* want to move forward, using new release 2.1.5 with relevant yang from 2.4
* Take content from TR-547 3.1+
   * suggestion to review it as is
   * see "used-physical-span". Table 29
* MC top nonnection or cross connection
* consider sub-mc top connection resilence
* 2.1.3 MC is ROADM-ROADM
* 2.3+ MC is End to End

### Kishore seeking purpose of POST without GET and Delete
* _**/data/tapi-common:context/tapi-notification:notification-context/notif-subscription={uuid}/subscription-filter**_
   * in 2.1.3 we have GET,PUT,POST,DELETE API
   * in 2.5 we have only POST API. 
* Kishore to open an issue

### Nigel talked about tidying up the TAPI repository
* remove duplication, improve organization of TAPI, TAPI-Home, TAPI-doc..., TAPI-Activities, TAPI-team-activities  

