### Attendees
* Nigel Davis
* Ramon Casellas
* Jonathan Sadler
* Arturo Mayoral
* Brian Johnson

### Announcements
* TAPI 2.1.5 and TAPI 2.5.2 candidate releases are still out for review by the steering team lead
  * Feedback requested by February 06, 2026
  * Feedback received: Request to add a high level summary of changes to the Readme file

### Upcoming dates
* April 13-17th : ITU-T SG15 - Questions 12 and 14 meeting (London)
  * Co-hosted by Nigel!
  * should look to promote ASON control plane in TAPI

### Release Plans
* TAPI 2.7 will supersede TAPI 2.6; once 2.7 exists, we will not prop from pre-2.6 to 2.6 nor backprop from 2.7 to 2.6
* Feedback that Q2 is not too late for ZR/ZR+ support, although we should consider backprop to 2.5.x
  * Arturo suggests that we're likely to see operators shifting focus to 2.5
* Add PM stream alignment with OAM (documentation validation and a model validation)
  * there was a potential issue in the PM streaming model definition with respect to the most advanced OAM
* Add linkage between IETF models and TAPI, which was a single property

### Feedback on NBI
* filtering on streaming --> request to have finer granularity to reduce volume (by object)
* PM is already gNMI (has filter for which PMs to stream)
* Note that Spotlight streaming is already on a per PM basis
* Action Arturo: clarify if the ask is:
  * include a specific set or to exclude certain PMs
  * and should the excluded ones not be captured at all or just to not stream them?
 
