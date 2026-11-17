### Attendees
* Nigel Davis 
* Gabriele Galimberti
* Jonathan Sadler
* Brian Johnson

### Recording
https://zoom.us/rec/share/etFh9YeuJRFhxlrDnOmkN_H_uOUHQtireUBK4rqwk9hTOFcPg_fIIRn6sBmfl4w.7lfLs5fdjdEPW2BJ

## Key Discussion Points

### ITU Sensing Support

- Jonathan proposed extending TAPI to support the **ITU sensing work**.
- Nigel agreed that the topic should be investigated, but **not as part of TAPI 2.7**.
- Jonathan will raise an issue so the proposal can be tracked and triaged for a future release.

### Control Plane / TR547

- Nigel has largely completed the **control-plane model and scenario descriptions** and is now reviewing the associated use cases.
- Existing provisioning and reporting use cases appear sufficient, so **additional use cases may not be required**.
- Protection and interactions between the control plane and SDN scenarios require some additional work.
- ITU-T **G.7701/G.7702/G.7703** mappings have been incorporated into **TR547**.
- TAPI-specific mapping material has effectively moved from the ITU work into TR547.
- Nigel intends to release the document and model for review once the substantive work is complete rather than delaying release for minor editorial corrections.
- Sam and the relevant ITU contributors will be asked to review the work to ensure alignment with the original requirements.

### TAPI 2.5 / 2.6 / 2.7 Compatibility

- Nigel identified a significant model misalignment introduced in **TAPI 2.6**.
- The intention is to restore the affected area in **TAPI 2.7** so that it aligns with **TAPI 2.5**.
- Nigel will review the 2.6 change history first to ensure none of the differences were intentional.
- **TAPI 2.6 will not be corrected directly** because 2.7 will supersede it.

### Release Priorities and Backlog

- The **control-plane work** remains the highest-priority deliverable because of external/customer and standards-body interest.
- Nigel has a significant backlog of open TAPI issues.
- Nigel allocated **Friday morning** to work through issues, starting with straightforward items.
- The **snapshot streaming work** has little immediate external pressure and is likely better deferred to **TAPI 2.8**.
- Recent issue activity included:
  - **Use Case 1E.1**
  - **OEM Profile**

### Tooling Discussion

- Brian and Nigel's action to investigate **Steve Orobeck's tooling/work** will be deferred until after the **TAPI 2.7 release**.
- Brian will respond that the team is currently focused on completing the release.

### AI / Agentic Tooling

- The group briefly discussed using **agentic AI** to reduce the workload and backlog.
- AI can produce useful results when given tightly defined and well-structured prompts.
- For less structured work, AI can potentially increase effort because generated results require verification and may contain hallucinations.
- The group expects agentic approaches to become increasingly important as the technology matures.

## Action Items

| Owner | Action |
|---|---|
| **Jonathan** | Raise an issue for potential TAPI support of ITU sensing. |
| **Nigel** | Complete the TR547 control-plane use-case review. |
| **Nigel** | Release the control-plane document/model for wider review once substantive work is complete. |
| **Nigel** | Ask Sam and relevant ITU contributors to review the control-plane work. |
| **Nigel** | Review the TAPI 2.6 model changes and restore TAPI 2.7 alignment with 2.5 where appropriate. |
| **Nigel** | Begin clearing outstanding TAPI issues, with dedicated time allocated Friday. |
| **Brian** | Respond to Steve Orobeck and defer the tooling discussion until after the TAPI 2.7 release. |
| **Team** | Defer snapshot streaming work toward TAPI 2.8 unless new requirements emerge. |

## Meeting Schedule

- **Next week's meeting will be cancelled** due to IETF, travel, PTO, and expected low attendance.
- The group will **reconvene in two weeks**.