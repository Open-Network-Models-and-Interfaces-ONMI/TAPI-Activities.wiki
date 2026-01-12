### Attendees
* Nigel Davis
* Roshan Joyce
* Jonathan Sadler
* Ken Cinque
* Kishore Kumar Kowthalam Gajula
* Brian Johnson


### Pagination
* Review of proposal included feedback that having a session plus offset/cursor options was not ideal
* Nigel walked through "last-entry-received" model where the client passes back a reference to the last object from previous response
  * does not force the need for a session or a shapshot of the data
     * note that the provider could still use a snapshot if they chose to
  * at the end of the list, could send a null object to tell the client there are no more items
  * if the last entry is the last record, then the subsequent response would be empty. Could send null object and use a successful return code
  * solution is not in iETF proposal --> should inject feedback
  
