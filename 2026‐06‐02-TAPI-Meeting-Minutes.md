### Attendees
* Nigel Davis
* Roshan Joyce
* Jonathan Sadler
* Kishore Kumar Kowthalam Gajula
* Brian Johnson

Zoom recording: 
https://zoom.us/rec/share/1kiFuC7nIrSNgo2BivmvkR9KsdihE_UWQTndyYOiiSNtXzcLkNdI5HVjFdMkZ_0r.4vsxyXIJ7a6BcgAO

The meeting focused primarily on ZR/ZR+ optical pluggable modeling and TAPI support, along with administrative planning for upcoming meetings.

### Meeting logistics
* Brian Johnson joined late and announced he would be unavailable for the next two meetings.
* Nigel offered to run the next meeting since Kishore would also be unavailable for one week.
### Outstanding issues
* Kishore requested Nigel's feedback on previously raised issues related to alarms and nested protection scenarios.
* Nigel agreed to review and respond.
### ZR/ZR+ modeling work
* Roshan presented progress reviewing the optical pluggable attributes spreadsheet and mapping attributes into TAPI models.
* Discussion covered modeling of: 
   * OTSI/OTSIMC and OTSIMCA layer protocol qualifiers.
   * Media-side optical channels and logical channel relationships.
   * Potential introduction of explicit ZR and ZR+ layer protocol qualifiers rather than relying on the more generic OTSIMCA model.
   * Need to add more DIGITAL_SIGNAL_TYPE (not just for ZR!)
   * Add new base type DIGITAL_SIGNAL_TYPE_ZR
   * Replace OTSIMCA with …n00ZR types
* The group generally favored a gradual migration approach, maintaining backward compatibility while introducing more precise modeling.
### Compatibility considerations
* Participants discussed the complexity of compatibility between: 
   * ZR and ZR+ modules.
* ZR plugs can support multiple transmission formats (16QAM – 400G, 8QAM – 300G, QPSK – 200G)
* They agreed that compatibility cannot always be determined solely by protocol identifiers and often depends on real-world optical and deployment conditions.
### Capabilities, profiles, and configuration
* Nigel argued that device capabilities should primarily come from an external capability repository/catalog rather than being discovered only after a plug is installed.
* Roshan suggested mapping many capability-related attributes to TAPI profiles.
* Brian noted that installed devices still need to report what is actually supported in a particular chassis and configuration.
### Spreadsheet review
* Roshan reviewed hundreds of attributes, identified duplicates, and mapped many items to existing TAPI/YANG constructs.
* Nigel cautioned that some historical decisions in the spreadsheet may not be fully reliable, as they were influenced by operator feedback and evolving standards discussions.
### Actions
* Roshan will upload his annotated spreadsheet and comments to the project repository.
   * excel at: [onmi2026.RJ.003_optical-pluggable-attributes-v00.xlsx [github.com]](https://urldefense.com/v3/__https:/github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Activities/blob/main/ContributionsForDiscussions/onmi2026.RJ.003_optical-pluggable-attributes-v00.xlsx__;!!OSsGDw!IRoeBiAkEzm5UwvLhCUmLx1D5P8pRllk_AUvGF1lDAA2OpCC58H3sHNfvaRr9Am6tUmiRRVa1m3WK7S29l1fLw$)
   * slides at [onmi2026.RJ.002_ZR_line_side_modeling.pptx [github.com]](https://urldefense.com/v3/__https:/github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Activities/blob/main/ContributionsForDiscussions/onmi2026.RJ.002_ZR_line_side_modeling.pptx__;!!OSsGDw!IRoeBiAkEzm5UwvLhCUmLx1D5P8pRllk_AUvGF1lDAA2OpCC58H3sHNfvaRr9Am6tUmiRRVa1m3WK7RnCjUEgQ$)
* Nigel will review Roshan's mappings and recommendations before the next meeting.
* Nigel will also review and respond to Kishore's outstanding issues related to alarms and protection scenarios.
The meeting concluded with agreement to continue the detailed ZR/ZR+ and TAPI modeling work offline and in the next scheduled session.