### Attendees

* Nigel Davis
* Dacian Demeter
* Gabriele Galimberti 
* Ken Cinque
* Brian Johnson

### TAPI Availability
* Nigel created issue 626 on Dacian's behalf
* Resilience for controller and orchestrator levels, with notifications and auto/manual switchover
* should allow for different vendors at each level, but same vendor within the level
* should be extensible for multiple active/standby pairs from different vendors at each level

### Link Update (use Connectivity Service to create links)
* very few link attributes missing from Connectivity Service (why is integrity not in CS?)
* some Connectivity Service attributes not relevant
* Nigel to present an update next week
* higher links (i.e. Ethernet, ODU) could have supporting trail or not - both fall under Connectivity Service type model
* Concrete examples discussed (both fit well):
   * PCS layer Ethernet connectivity (router to optical device) 
       * can this be implicitly created during creation of a MAC layer Ethernet link (router to router) if the optical edge devices are include constraints?
   * client regen - non-OTU link between optical device client ports at domain boundaries

### Release 2.7
* Nigel walked through the proposed list with suggested primes
* Dacian recommended some priority changes
* team agreed this is a reasonable list
* Brian to send email to Arturo to request passing the list by the TIP/MUST team for feedback


