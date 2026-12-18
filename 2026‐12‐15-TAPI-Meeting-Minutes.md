### Attendees
 - Nigel Davis
 - Gabriele Galimberti
 - Ravi Shankar
 - Kishore Kumar Kowthalam Gajula

### Recording
- https://zoom.us/rec/share/XgaomTvnuIaKvwrXnLgmlESKVLZP7QE5m5gXzvp4N8barN2sWblMGasmdtnpOEq9.AAvHUDLwvvMDEsMw

# TAPI Working Group Meeting Summary

## 1. OAM Profile and Job Service Enhancements

- **YANG Read-Only Issue:** Existing OAM profiles are read-only due to their placement in the YANG tree, preventing direct creation and modification.
- **Proposed OAM Profile Service:** Introduce a writable, intent-based service that creates and deletes OAM profiles without changing the existing profile representation.
- **Lifecycle Management:**
  - Prevent deletion of profiles referenced by active OAM jobs.
  - Introduce an `administrativeAvailability` property to represent intermediate states during locking.
  - Add OAM Job Service modification and deletion capabilities.
  - Allow profile replacement by creating a new profile, updating job references, and deleting the old profile.
- **Existing Profiles:** Consider adopting existing read-only profiles into the new service model.
- **Status:** Significant development effort is required. Inclusion in TAPI 2.7 versus 2.8 remains undecided.

## 2. TAPI Release Planning

- **TAPI 2.7:** Target delivery in January, prioritizing nearly completed control-plane enhancements and existing YANG fixes.
- **TAPI 2.8:** Potentially address the larger OAM profile lifecycle changes and photonic model corrections.
- Some OAM corrections may also need to be backported to TAPI 2.5.
- **Action:** Nigel, Kishore, and Brian will coordinate release scope, priorities, and scheduling before the holiday break.

## 3. Control-Plane Preferred Route and Resource Reservation

- Discussed preserving resources for a preferred route while traffic temporarily uses an alternate route.
- **Proposed solutions:**
  - Use connection switches to distinguish active and inactive traffic paths while retaining reserved resources.
  - Support asymmetric routing and dual-casting scenarios.
  - Use hierarchical connections to represent end-to-end paths containing multiple regenerators.
- **Next Step:** Await reviewer feedback before incorporating additional text and diagrams into TR-547.

## 4. Streaming and Backpressure

- **Use Case 0.5:** Discussed sophisticated backpressure when clients cannot consume streaming data quickly enough.
- Possible vendor-specific mechanisms include:
  - Alarm intermittency detection to reduce repetitive notifications.
  - Intelligent alarm filtering and aggregation.
  - Adjusting queue compaction and reporting fidelity.
- Providers can estimate client lag through queue positions and communication buffers.
- **Conclusion:** Backpressure strategies remain implementation-specific rather than prescribing a mandatory mechanism.

## 5. Streaming Internal Loss Detection

- **Use Case 1.2:** Discussed detecting internal component failures and data loss.
- Providers may use `paused` and `aligning` states to indicate temporary interruptions or internal recovery.
- These states are optional and depend on implementation capabilities.
- **Conclusion:** TAPI provides mechanisms to communicate recovery conditions but does not mandate specific internal loss-detection methods.

## 6. Performance Monitoring Streaming

- **gNMI/Protobuf streaming is optional**, not mandatory for every TAPI implementation.
- PM data can also be streamed using WebSockets.
- gNMI/Protobuf is preferred for high-volume PM streaming because of its efficiency, with approximately one-quarter of the payload size discussed.
- **TR-548 Section 6.2:** Existing conformance wording is potentially misleading and should explicitly apply only to implementations supporting gNMI/Protobuf PM streaming.

## Action Items

| Owner | Action |
|---|---|
| Nigel Davis | Update protocol-property wording to clarify mandatory and backward-compatible attributes. |
| Nigel Davis | Refine the OAM Profile Service proposal and lifecycle handling. |
| Nigel Davis, Kishore Kumar, Brian Johnson | Meet to determine TAPI 2.7/2.8 scope and release scheduling. |
| Nigel Davis | Obtain reviewer feedback on preferred-route reservation and hierarchical connection proposals. |
| Kishore Kumar | Raise an issue to clarify TR-548 Section 6.2 conformance wording. |
| Nigel Davis | Update TR-548 wording to clarify optional gNMI/Protobuf support. |

## Key Takeaways

- **TAPI 2.7 delivery is the immediate priority**, with larger OAM and photonic corrections potentially deferred to 2.8.
- The proposed **OAM Profile Service** addresses YANG read-only limitations while preserving existing profile structures.
- Control-plane enhancements aim to support preferred-route reservation, regeneration, and complex connection hierarchies.
- Streaming backpressure and internal recovery mechanisms remain largely implementation-specific.
- **WebSocket PM streaming remains supported**, while gNMI/Protobuf offers a more efficient alternative for high-volume performance data.

**Overall:** The meeting focused on resolving outstanding modeling issues, clarifying streaming behavior, and balancing feature completeness against the need to deliver TAPI 2.7 promptly.