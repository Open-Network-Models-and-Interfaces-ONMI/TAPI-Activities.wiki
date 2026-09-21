### Attendees (minutes scribe was not in attendance so this list may be inaccurate)
* Nigel Davis
* Gabriele Galimberti
* Ken Cinque
* Brian Johnson

Zoom recording: https://zoom.us/rec/share/4nMkcKpIENQa4OmnWhUxaMMV_SG980bM5-i_4CWOA2I-jMRDpBfVX6hkoVn9v5Jh.J9IpiuoGQz8xOVlP

## Discussion Summary

- The group reviewed outstanding TAPI issues and closed several items that were already implemented, including pagination support, physical-route changes, inventory-string corrections, and protobuf/protocol-file updates.
- Several lower-priority or insufficiently mature items were moved to **TAPI 2.8** to reduce pressure on the nearer-term release. The broader team will be asked to review the 2.8 list and raise any objections.
- A use case involving **service/client priority when available bandwidth is reduced** needs further definition. The group agreed that the detailed use case should be developed before deciding how it should be modeled.
- The group discussed improving **release/update notification processes**, particularly how users of an existing release learn about fixes made to that release. This remains an open process issue.
- The team discussed restructuring complex **TR-547 use cases** into smaller units so compliance can be expressed more precisely rather than marking an entire large use case as non-compliant. Further discussion with Arturo and the broader group is required.
- Considerable discussion focused on requesting **multiple diverse connectivity services simultaneously**. Routing the services independently can create resource conflicts because the first route has no knowledge of the subsequent diverse route.
- The preferred conceptual approach is to allow a client to request a **list of related services/routes that are computed together**, initially focusing on two diverse paths while keeping the model extensible to more than two.
- Centralized path computation appears better suited to this multi-path/diversity problem, particularly for multi-domain scenarios. The item was considered too complex for the immediate release and was moved to **2.8**.
- Nigel reported progress on the **control-plane YANG/UML work**. The YANG compiles successfully, with most proposed properties implemented. Some TR-547 naming/text work remains.
 
## Actions
- **Brian:** Send the broader team the list of issues moved to **2.8** and ask whether there are any objections.
- **Nigel:** Complete the remaining TR-547 naming/text updates.
- **Nigel:** Push the updated **UML, YANG, and TR-547 material** to his fork and provide a compact document collecting the relevant changes for review.
- **Team:** Revisit items requiring Kishore, Arturo, Roshan, or broader-team input when the appropriate participants are available.