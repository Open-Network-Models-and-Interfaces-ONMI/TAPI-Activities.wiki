### Attendees
* Nigel Davis
* Arturo Mayoral
* Roshan Joyce
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

[Meeting recording](https://zoom.us/rec/share/If8FjQcoAgGLtCjdDaZa3KpRn6Azqmt-N-8TcBw26dDICTLBIdjvQUeCLA9pfTN8.Bf9tXaU4l2FNDDzZ)

### ZR/ZR+ 
* Host side deep dive
  * Is there a benefit to reporting all points?
    * vs "plug/host interconnect" fault
    * vs reporting an array of lane operational states
  * Expected troubleshooting:
    * replace plug with same
    * replace with different model (but equivalent specs)
    * see where fault follows
    * if host blamed
      * have cage inspected for bend pins or other physical damage
    * if inconclusive
      * use host cli to dump detailed points
  * if modeling points
    * model against plug
    * separate points (example)
      * detected-condition-name: PRE-FEC-BER
      * detected-condition-qualifier: Lane_<x>_<high/low>_<warning/alarm>
    * openconfig - provides key-value pair to report, no recommendation on granularity

### Previous open actions
* TAPI 2.5.2 
   * Action Brian: update wiki pages and release diagrams 
   * Action Brian: announcement on TST and TAPI receiver lists (but not LF newsletter)
* Check Andre's slide pack to see if nested protection is covered.
* ZR/ZR+: need to check TAPI coherent interface attributes vs iETF draft

### Future topics
* Active path reporting for control plane


