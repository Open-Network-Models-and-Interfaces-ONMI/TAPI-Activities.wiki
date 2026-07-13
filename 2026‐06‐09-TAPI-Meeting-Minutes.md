### Attendees
* Nigel Davis
* Jonathan Sadler
* Ken Cinque

Zoom recording:
https://zoom.us/rec/share/Y-DqDTCueu-HJ7a5UBb910OnvDLUoWxtg37A5K2o4tgaHY0znuRiCq9vhwqBvpKB.5T5dGby09rF_1v_I

### Summary
Much of the planned agenda could not be completed because key participants (especially Kishore, who was expected to lead the meeting, along with Roshan and others) were absent.
### General Discussion
* Nigel and Jonathan discussed colleagues who are retiring, particularly Steven, noting that many people in standards work continue participating even after retirement.
* They reflected that standards work is often more of a "hobby" alongside a primary job, so retirement does not necessarily end participation.
### Meeting Attendance and Agenda
* Several expected participants were unavailable.
* Nigel had reviewed eight outstanding issues ahead of the meeting, but most required input from absent contributors such as Kishore, Roshan, and Arturo.
* Because attendance was low, meaningful decisions could not be made.
### TR547 / Release 2.7 Timeline
A major topic was the status of Release 2.7:
* The original target was end of the current quarter.
* Nigel proposed moving the release out by one quarter.
* Reasons: 
  * Limited contributor availability and progress.
  * Operators, particularly those in the Telecom Infra Project (TIP) community, are currently focused on: 
    *Test automation
    * Deployment of version 2.5
  * There is no strong pressure from operators to deliver 2.7 immediately.
* Jonathan agreed with the proposal.
* Nigel believes the additional quarter would allow completion of: 
  * Control plane work
  * ZR/ZR+ plug modeling
  * Resolution of outstanding issues
### ZR Plug Modeling Work
* Nigel provided an update on ZR plug modeling:
* Progress has been made on modeling the backside/lane status of plugs.
* His proposal is to: 
  * Represent operational status per lane rather than as a single aggregate state.
  * Keep lane fault indications separate from traffic-level details.
* Detailed diagnostics should remain in lower-level controllers since troubleshooting often involves multi-vendor equipment and cannot be fully exposed at the higher control layer.
* Roshan has been reviewing plug properties and is expected to continue refining the property set.
### Control Plane Work
Nigel reported that:
* Control-plane modeling will not be ready by the end of the current quarter.
* It should be ready by the end of the following quarter.
* An upcoming ITU contribution will position TAPI as a solution for: 
  * SDN control
  * ASON control-plane functions
* Additional modeling and text updates are in progress.
### ITU Standards Discussion (SKI Key Issue)
Jonathan raised an issue he intends to revisit at an upcoming ITU meeting in Montreal:
* The SKI key appears in G.709.1, but was not incorporated into related recommendations (784/785).
* Jonathan believes this may be due to a handoff gap between Question 11 and Question 14.
* He stressed the importance of using a key-management protocol rather than a management interface for key distribution.
* The concern is driven by re-keying requirements: 
  * Common Criteria guidance may require re-keying every hour or every gigabyte transferred.
  * On modern 800G interfaces, that could mean re-keying extremely frequently (fractions of a second).
* Both agreed that such requirements may be impractical and warrant further discussion.
### Ken Joins and Receives Recap
When Ken Cinque joined:
* Nigel summarized: 
  * The proposal to delay Release 2.7 by one quarter.
  * Control-plane progress.
  * ZR plug work.
  * Outstanding issue reviews.
* Ken asked whether operators were pushing for the current schedule.
* Nigel clarified that TIP operators are focused elsewhere and are not currently demanding a 2.7 release.
### Outcome
* The meeting never achieved a quorum.
* Since the designated meeting leader was absent and the key discussion participants had not joined, the group agreed to end the call.
* Nigel plans to run the meeting next week and revisit: 
  * Release 2.7 planning
  * ZR plug properties
  * Control-plane work
  * Outstanding issues requiring input from absent contributors.

