### Attendees

* Nigel Davis
* Gabriele Galimberti
* Jonathan Sadler
* Ravi Shankar (Nokia, new participant - welcome!)
* Kishore Kumar
* Brian Johnson

### Recording:
https://zoom.us/rec/share/KbMC0m8EPuBsGeJwEZfvE8ihwz3uY3tHCsyIUq77ww6QwvP-69flzGoYmUpQFVIk.DujyDfkXrG8hYAgb

### Key Discussion Points
* **IETF update**: Nigel reported that recent IETF work on plug-related properties may provide useful material for TAPI. The IETF equipment model is also progressing and remains a possible alternative to the current TAPI equipment model.
* **TR547 control plane**: The control-plane work is essentially complete and is approaching readiness for review.
* **Monitoring model clarification**: An issue raised by Arturo exposed incorrect wording around monitoring points. The yellow points represent active monitoring, while grey points represent locations where monitoring could potentially be enabled.
   * Monitoring can occur at OTSiMC granularity, even though switching/connectivity remains at the broader Media Channel (MC) layer.
   * The associated connection between monitoring points should be optional.
   * Channel/MC power was identified as an example of information that could be monitored.
* **Unexpected 2.5/2.6 differences**: Investigation of the monitoring issue uncovered a larger set of undocumented or insufficiently documented changes between releases. Nigel is reviewing these to determine which changes were intentional and whether any introduced backward-compatibility problems.
* **Photonic YANG/UML**: The proposed approach is to return to the TAPI 2.5 model, then incorporate applicable 2.5 patch changes in a backward-compatible manner.
   * Additional changes introduced in 2.6 will be investigated separately.
   * TR547 will be checked to ensure it aligns with the corrected model.
* **Deprecated elements**: Deprecated UML/YANG elements have been more explicitly marked with "This is deprecated" to make their status clearer to users.
* **Node terminology**: TR547 is being updated to clarify the meaning and graphical representation of a node/node fragment, including distinguishing this usage from a YANG node.
* **Transitional-link text**: Requirements that were accidentally lost when transitional links were deprecated have been restored to the appropriate model requirements.
* **TAPI 2.7 schedule**: The original end-of-November target is no longer realistic. Nigel will review the remaining issues and identify items that can be deferred so the release can be completed as soon as practical.
* **New participant**: Ravi Shankar from Nokia joined the call and was welcomed to the group.

### Actions

* Nigel
   * Correct the monitoring-point wording and respond to Arturo's issue.
   * Split the undocumented 3.1/3.2 differences into a separate issue.
   * Review undocumented release differences and backward-compatibility concerns.
   * Attempt to integrate the 2.5 patch into the YANG/UML in a backward-compatible way.
   * Verify TR547 against the corrected photonic model.
   * Review the remaining 2.7 issues and identify candidates that can be deferred.

* Kishore
   * Review issue 694, particularly the node-related clarification and any backward-compatibility implications.

### Overall

The meeting focused primarily on stabilizing TAPI 2.7 and TR547, correcting ambiguities in the photonic/monitoring model, and resolving potentially non-backward-compatible changes introduced after TAPI 2.5. The team agreed to prioritize compatibility and traceability over retaining undocumented restructuring, while reducing the remaining 2.7 scope where possible.