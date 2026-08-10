### Attendees (minutes scribe was not in attendance so this list may be inaccurate)
* Nigel Davis
* Roshan Joyce
* Gabriele Galimberti
Unknown:
* Arturo Mayoral
* Jonathan Sadler
* Kishore Kumar Kowthalam Gajula
Absent:
* Brian Johnson

Zoom recording: https://zoom.us/rec/share/s5rkhtPeFGZYFVqqzLtAvuWZBqNagTosaztu3_wh5D5Kl4bRkz5xt0tBY6XrW4OZ._TrC_FzOOCBU_ax2 

## Overview
The meeting focused on reviewing open OAM (Operations, Administration, and Maintenance) modeling issues, planning work for the upcoming 2.7 release, and discussing documentation and YANG/UML consistency concerns. Participants also briefly discussed scheduling and availability for follow-up sessions.

## Key Discussion Points

### Release Planning
- Agreed to target current OAM-related issues for the **2.7 release**.
- Decided to decouple **2.5 fixes** from 2.7 work to avoid delaying delivery.
- Goal is to complete 2.7 updates by the end of September and backport applicable corrections to 2.5 afterward.

### OAM Deprecation and Documentation
- Reviewed issues related to deprecated **OAM Job** structures.
- Identified gaps where deprecation information is present in UML but not clearly visible in YANG descriptions.
- Nigel proposed adding explicit deprecation notices to YANG descriptions and corresponding UML documentation.
- Agreed that deprecated structures should be clearly marked while maintaining support for backward compatibility.

### PM Data and Time-of-Day Alignment
- Discussed the `time-of-day-alignment` parameter, which lacked adequate documentation.
- Determined that it is used to align measurement intervals to standard clock boundaries (for example, hourly or 15-minute intervals) to improve correlation across network elements.
- Nigel will add explanatory documentation for this parameter.
 
### Lifecycle and Data Retention
- Reviewed lifecycle concerns related to PM data, descriptors, and services.
- Discussed how archived PM data references associated descriptors and the implications for deletion and retention behavior.
- Nigel will develop a lifecycle proposal for review in September.
 
### PM Parameter Modeling
- Reviewed issue reports identifying missing PM parameter mappings.
- Discussed alternative approaches for modeling PM parameters and thresholds.
- Nigel noted a longer-term desire to move toward more pattern-based and model-driven approaches instead of manually maintained YANG definitions.
 
## Decisions
- Continue resolving OAM-related issues under the 2.7 release plan.
- Add explicit deprecation information to YANG and UML documentation.
- Document the purpose of the `time-of-day-alignment` parameter.
- Schedule a smaller working session next week (Nigel, Roshan, and Kishore) to refine issue proposals.
 
## Action Items
- **Nigel**
  - Review and clean up resolved issues in the issue tracker.
  - Add deprecation notices to relevant YANG and UML artifacts.
  - Document `time-of-day-alignment`.
  - Review OAM Job references and determine which should remain for backward compatibility.
  - Develop a lifecycle proposal for PM data retention and deletion behavior.
  - Prepare recommendations for PM parameter modeling issues.

- **Roshan**
  - Review Nigel's updates and validate issue resolutions.
  - Participate in follow-up discussions on PM modeling and OAM issues.
 
- **Gabriele**
  - Create a new issue describing concerns regarding operational modes, application identifiers, and related topics.

- **Team**
  - Review proposed changes and continue discussion in early September after vacation/OIF scheduling conflicts.