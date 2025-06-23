### Attendees

* Nigel Davis
* Arturo Mayoral
* Dacian Demeter
* Gabriele Galimberti
* Jonathan Sadler
* Ken Cinque
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

### Release 2.6
* TAPI Newsletter - blog: suggestion to include this in the July LF newsletter
* deadline for submission is unknown
* Check with Nigel about existing text for the blog

### Release 2.7
* Reviewed the latest view of content
* Feature spreadsheet: [FeaturesAndWorkFor2.7.xlsx](https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Activities/blob/main/ContributionsForDiscussions/FeaturesAndWorkFor2.7.xlsx)

### Scheduling concerns
* July 1st Cancelled - Brian off (Canada Day) + Nigel (who is not Canadian and doesn't work for a Canadian company yet has been granted the holiday :) 
* July 22nd - may conflict with iETF - TBD
* summer vacation (voluntary disclosure)
   * Jonathan - July 9-22
   * Nigel - first 1/2 of August

### Alarms
* Enums seem to be duplicated - is one instance obsolete? 
* update: Alarm category should be deprecated
* Nigel to raise an issue

### Issue 649 - notification of changes to intent - notified on connections or connectivity services?
* Intent should remain according to the desire of the primary controller.
* Changes detected in the network should be notified against the connection. The controller decides the severity of any conflicts and determines if any corrective action is required. The role of the receiving controller (primary vs backup) should be considered in the determination of corrective action.
* In the case of hierarchical controllers, if a change to intent is made by the lower controller, then the change should be notified against the connectivity service.
* TAPI controller redundancy capability would be required to journal intent changes from the primary controller to backup controller(s)

### Inverse multiplexing
* Nigel to look for Andrea's diagrams to support a discussion
* If not located, Kishore to create an issue to make sure this doesn't get missed

### Brief introduction to dueling AI tools for our benefit
* Nigel experimented using AI (ChatGPT + others) for writing testcases
* Moderate success on first pass, but then the result was put up for critique by another AI tool. The result of that passed back into the original as a suggestion for improvement. Subsequent integrations showed an improvement in quality
* Surprise discovery: AI can read UML !
* fingers crossed that this can generate reasonable testcases that can then be reviewed and tweaked


