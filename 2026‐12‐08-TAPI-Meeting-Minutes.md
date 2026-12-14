### Attendees
 - Nigel Davis
 - Kishore Kumar Kowthalam Gajula
 - Ravi Shankar 
 - Brian Johnson

### Recording
https://zoom.us/rec/share/UBdIHUaNuMCNyc3nh1fVAGMwC8VNvC3a-lMj-JmIblRUCEKH5C9N_qK26T4eYk3o.12UMOG6_85m5z_6J

## 1. TR-548 Streaming Use Cases

- **Normative use cases:** Streaming use cases ST0.1–ST0.9 and ST1.1–ST1.2 are normative and require appropriate provider-side support.
- **Informative use cases:** Remaining use cases are informative, although several describe behaviors inherently supported by normative requirements.
- **Tombstone retention:**
  - Tombstones are retained for a configurable period rather than indefinitely.
  - Retention duration is a provider/vendor choice based on recovery requirements and storage considerations.
  - Example configurations include a 30-minute compaction delay with 4-hour tombstone retention.
  - The default value of `forever` should generally be overridden.
  - Retention parameters should be advertised through the supported stream types properties.
  - Clients disconnected beyond the retention period may require full realignment using a mark-and-sweep process.
- **Streaming pause:** Pausing a stream is an internal provider decision, not an operation exposed through the client API.

## 2. Control Plane and TR-547 Updates

- **Control plane review:** Nigel submitted the control plane material to Sanway for review. Feedback is expected within approximately one week.
- **TR-547 corrections:**
  - Arturo acknowledged corrections to monitoring-point diagrams and descriptions.
  - Colored symbols now correctly indicate active monitoring points.
  - Grey symbols represent potential monitoring locations without active monitoring points.
- **Backward compatibility:** Nigel identified unintended changes to properties between TAPI 2.5 and 2.6. He intends to restore the 2.5 definitions and reapply the necessary changes.

## 3. OAM Profile Lifecycle Management

Nigel presented a proposal addressing OAM profile creation, modification, and deletion.

### Identified Problems

- OAM profile properties are currently read-only, complicating profile creation and modification.
- Profiles can be created but lack a corresponding deletion mechanism.
- Deleting profiles already referenced by OAM jobs or services requires lifecycle management.

### Proposed Solution

- Introduce an **OAM Profile Service** to manage profile creation, modification, and deletion.
- Add administrative-state handling to support controlled deletion.
- Use a `shutting-down` condition to prevent new profile usage while existing dependencies are resolved.
- Permit deletion once the profile reaches the appropriate locked state.
- Allow providers to define policies for handling profiles still in use.
- Deprecate the existing profile creation mechanism in favor of service-based operations.

### Release Considerations

- Develop and review the solution for **TAPI 2.7**.
- Backport the corrected mechanism to **TAPI 2.5**, subject to review.
- Define associations between OAM Profile Services and OAM jobs/services.

**Status:** Proposal discussed positively, but no final approval was recorded.

## 4. ASON Rerouting and Regeneration (Issue #705)

Nigel presented an approach for preserving the preferred route of a service following control-plane rerouting.

### Key Discussion Points

- TAPI paths describe potential routes but do not reserve network resources.
- The requirement may involve **preserving resource reservations on the original route**, even when traffic has been rerouted.
- TAPI connections could represent reserved but inactive resources.
- Additional connection states may be required to distinguish:
  - Resources allocated and actively used.
  - Resources allocated but not currently used.
- The solution must accommodate partially overlapping original and restoration routes.
- Brian highlighted the distinction between maintaining reservations at the TAPI server and enforcing them within the underlying control plane.
- Further clarification is required to establish whether reservations must be propagated to the ASON control plane.

**Status:** Requirements clarification pending before detailed modeling proceeds.

## 5. Action Items

| Owner | Action |
|---|---|
| Nigel Davis | Follow up with Sanway regarding control plane review feedback. |
| Nigel Davis | Confirm whether Arturo has additional comments on TR-547 corrections. |
| Nigel Davis | Address backward compatibility of properties between TAPI 2.5 and 2.6. |
| Nigel Davis | Refine the OAM Profile Service proposal, including lifecycle states and deletion behavior. |
| Nigel Davis | Clarify Issue #705 requirements with the originators, particularly resource reservation and control-plane enforcement. |
| Kishore Kumar | Review TR-548 streaming retention properties and raise a clarification issue if necessary. |
| Working Group | Review the proposed OAM Profile Service approach before proceeding with implementation and backporting. |

## 6. Key Outcomes

1. **Streaming:** Normative use cases and provider responsibilities were clarified.
2. **Tombstone retention:** Confirmed as provider-configurable and requiring explicit advertisement to clients.
3. **OAM profiles:** A service-based lifecycle model was proposed to address creation, modification, and deletion limitations.
4. **ASON rerouting:** Distinguished route history from active resource reservation, identifying a potential need for additional connection states.
5. **Release planning:** OAM profile improvements are being considered for TAPI 2.7, with intended backporting to 2.5.
