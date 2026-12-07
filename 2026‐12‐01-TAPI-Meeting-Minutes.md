## Attendees
- Nigel Davis
- Gabriele Galimberti
- Jonathan Sadler
- Kishore Kumar
- Brian Johnson

## Recording
https://zoom.us/rec/share/Xa58ekNfGt_74AbSsYJL5WxTW7GVBtbSo1YX4oKCdOEt-CRrveEy-6J-XfmHOhY.F8uhbenpBabYQPck

## Key Discussion Points

### 1. TAPI 2.7 Updates and Issue Resolution
- **Control Plane Documentation:** Nigel updated Sections 7, 8, and 9, incorporating control-plane scenarios, references, and abbreviations. Changes are ready for review.
- **Issue #694 (OTSiMC Monitoring):** Corrected descriptions distinguishing potential monitoring points from instantiated monitoring points.
- **TAPI 2.5 vs. 2.7:** Separate issues will track fixes for each release due to differences in document structure and delivery schedules.
- **Backward Compatibility:** Nigel plans to restore the TAPI 2.5 photonic properties structure and incorporate agreed changes into 2.7, avoiding incompatible restructuring introduced in 2.6.

### 2. OAM Profile Configuration (Issue #684)
- Current OAM profiles are read-only, preventing operators from configuring them directly.
- Nigel proposed introducing a writable **OAM Profile Service**, following the existing Connectivity Service pattern.
- The service would accept configuration parameters and instruct the controller to create corresponding read-only OAM profiles.
- Future enhancements could support more sophisticated profile lifecycle management.

**Outcome:** Nigel will draft the OAM Profile Service definition for review, initially using YANG.

### 3. Path Preservation During Network Restoration
- Brian raised an issue concerning preservation of original OTSiMC connections and routes during restoration, particularly when regenerators are involved.
- Nigel explained that connections represent actively allocated resources and may disappear during rerouting.
- **TAPI Path objects** are intended to preserve routing information independently of active connections.
- The group identified a potential modeling gap: TAPI supports Path Sets but may lack a mechanism for representing a **sequence of paths** across multiple regeneration segments.
- Such a mechanism could preserve original routing information without reserving wavelengths or other resources.

**Outcome:** Nigel will investigate whether existing Path objects adequately support regenerated restoration scenarios or whether a Path Sequence concept is needed.

### 4. TR-548 Streaming and Log Retention
- Kishore questioned the meaning of indefinite log retention in TAPI streaming.
- Nigel clarified that **compacted logs preserve current state indefinitely**, rather than retaining an unlimited history of changes.
- Compaction delays preserve recent changes, while tombstone retention determines recovery and synchronization behavior.
- Clients can synchronize with network state by reconnecting to the stream without requiring separate GET operations.

**Streaming Transport Options:**
- **WebSockets:** Preferred for general TAPI streaming.
- **Server-Sent Events (SSE):** Permitted alternative.
- **gNMI:** Recommended for performance monitoring due to efficiency, but currently modeled only for PM streaming.

### 5. Release Planning and Scheduling
- TAPI 2.7 updates remain the immediate priority.
- TAPI 2.5 maintenance updates are deferred until the following year.
- Holiday availability was discussed, with anticipated meeting interruptions on December 22 and 29.

## Action Items

| Owner | Action | Target |
|---|---|---|
| Nigel Davis | Send updated control-plane documentation for review | ASAP |
| Nigel Davis | Request Arturo's review of Issue #694 corrections | ASAP |
| Nigel Davis | Transfer OTSiMC monitoring corrections into TAPI 2.7 | Next meeting |
| Nigel Davis | Restore photonic properties compatibility with TAPI 2.5 | Next meeting |
| Nigel Davis | Draft writable OAM Profile Service for Issue #684 | Next meeting |
| Nigel Davis | Investigate Path/Path Sequence support for regenerated restoration | TBD |
| Kishore Kumar | Review TR-548 compacted-log and tombstone-retention behavior | TBD |
| Kishore Kumar | Confirm and close Issue #696 | Completed |

## Key Takeaways

1. **Backward compatibility** remains a major priority for TAPI 2.7.
2. **OAM Profile Service** is the proposed mechanism for enabling profile configuration while preserving read-only profile objects.
3. **Path preservation during restoration** may require additional modeling for multi-segment regenerated connections.
4. **TAPI streaming** uses current-state retention and compaction to support efficient synchronization and recovery.
5. Several documentation and modeling changes are progressing toward review, with outstanding work targeted for the next meeting.

## Scheduling notes:
* No call will be held on December 22nd and 29th due to holidays