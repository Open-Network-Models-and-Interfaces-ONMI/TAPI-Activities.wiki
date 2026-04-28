### Attendees
* Nigel Davis
* Arturo Mayoral
* Jonathan Sadler
* Ken Cinque
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

[Meeting recording](https://zoom.us/rec/share/W_d0zeMthbu8rqk5bsWVQ5rXR6pAjHMNHhKSpSD5m8I4bdyJyYDVoKra1bj0EhAR.PpBxnc_-TjkxY72L)

###  ITU-T SG15 - Questions 12 and 14 meeting (London)
* Co-hosted by Nigel!
* Topics included Agentic AI, ASON and coherent plugs

### ASON control plane
* Ciena / ZTE presented on ASON in TAPI as a realization of ITU-T 7702
* Huawei presented an alternative based on ACTM (Active Transport Control Mechanism)
* Accepted that there could be two representations
* Some concern that it was overly detailed, and the suggestion was, in the meeting was to pull out some of the details
* And provide a translation between IUT-T and TAPI - Nigel mentioned an additional table for TR-547 could provide this
* Architecture picture to be removed from ITU-T contribution

### ZR/ZR+ 
* ITU-T-g.7711 - specification for "Expression of capabilities of things", i.e. capabilities of ZR/ZR+ plugs in this case
* hasn't been developed in TAPI
* IETF activity to flesh this out; could be leveraged in TAPI
* component system pattern discussed
* Host/line side way forward:
   * Nigel mentioned he can look at properties being identified in iETF for the line side
   * host side discussed in TIP call
      * reasonable agreement that state/PMs/alarms should be reported against an abstract model and and not a detailed model
      * Brian raised potential to report against plug as the TAPI functional model is not covering MAC Ethernet links
           * MAC Ethernet link would be the L2 equivalent to the client in muxponder for the L1 case
* Links for material can be found in the publicly available slides that Nigel presented at IETF 125:
[slides-125-ccamp-wdm-pluggable-modelling-00](https://datatracker.ietf.org/meeting/125/materials/slides-125-ccamp-wdm-pluggable-modelling-00)
* Main concern about controlling the plug independent of the router is around total power/thermal dissipation 
   * TBH, neither side has the detail (Router doesn't know how much power the plug draws in different modes, plug vendor doesn't know the router budgets)

### SKI key (FlexOSec)- supposed to be from EMF but not recognized by them?
* TAPI intersect: maybe management interface to set the key

### Alarms on a CEP without a connections
* Some possible scenarios mentioned - to follow-up in next call
   * i.e. physical route shows the addition detail but general model does not provide links and CEPs on the internal equipment
   * alarms should be elevated to the connection but maybe not all controllers are doing this

### Previous open actions
* TAPI 2.5.2 
   * Action Brian: update wiki pages and release diagrams 
   * Action Brian: announcement on TST and TAPI receiver lists (but not LF newsletter)
* Check Andre's slide pack to see if nested protection is covered.

### Future topics
* Active path reporting for control plane


