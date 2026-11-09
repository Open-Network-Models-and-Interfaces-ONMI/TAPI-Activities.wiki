### Attendees
* Nigel Davis 
* Gabriele Galimberti
* Kishore Kumar

### Recording
https://zoom.us/rec/share/KnTZOIezJmoDoQw2oD2fnxtVbC6x2-che9QHlUXbQfc-TmsHZeHLzctt-RfVuizo.ilFjlZwl5rJ71hAi

### OAM Profile Configuration
- Kishore raised the need to make currently read-only OAM profile parameters configurable by operators.
- Nigel explained that directly changing the existing OAM profile attributes from read-only to read-write would likely break YANG/TAPI backward compatibility.
- The preferred approach is to introduce an **OAM Profile Service** containing writable equivalents of the appropriate profile parameters.
- The service would create/configure the profile, while the existing OAM Profile would remain read-only.
- Nigel will explore this model and prepare a proposal, initially targeting **TAPI 2.7**, with potential back-porting to **2.5.x**.

### OAM Profile Type / Application
- The group discussed distinguishing profiles used for different applications, including analog and digital OTN/PM scenarios.
- A simple analog-versus-digital distinction may not be sufficient.
- A **Profile Application** property is being considered to provide a more precise classification.
- Nigel will further investigate this area and prepare a proposal.

### MIP Usage in OAM Service Points
- The group clarified that the **MIP reference is optional** within an OAM Service Point.
- The `isMIP` Boolean is mandatory, but its value may be `true` or `false`.
- MIPs therefore only need to be represented when required by the applicable OAM scenario.
- TR-547 contains provisioning/reporting scenarios and diagrams illustrating MIP usage.
- Kishore will review these scenarios and create an issue if additional clarification is required.

### Scaling TAPI Network Data Retrieval
- Kishore raised concerns about obtaining network information from very large networks, particularly during initial synchronization.
- Several existing TAPI mechanisms were discussed:
  - Retrieve information **node-by-node** rather than retrieving the entire context at once.
  - Use **pagination** for large collections.
  - Use **streaming/notifications** to maintain synchronization after initial alignment.
  - Divide a network into **multiple topologies or regions**.
  - Use hierarchical topology modeling where nodes can encapsulate lower-level topologies.
- For permanently partitioned networks, regional/topology-based retrieval appears to be a practical solution.
- For arbitrary subsets, the appropriate solution depends on the controller's alignment strategy and exactly what information must be retrieved.

## Actions

- **Nigel**
  - Develop an OAM Profile Service proposal for configurable OAM profiles.
  - Investigate the Profile Application/Profile Type modeling approach.
  - Target these proposals for discussion in the next meeting.

- **Kishore**
  - Review the TR-547 MIP scenarios and raise an issue if further clarification is needed.
  - Create an issue describing the large-network/subnetwork retrieval problem, including:
    - Northbound vs. southbound usage.
    - Whether the consumer requires the entire network or a subset.
    - Alignment/synchronization strategy.
    - Approximate network/device scale.
    - Whether network partitioning is permanent or dynamic.

## Other Update

Nigel reported limited progress on the **TR-547 control-plane work**. Additional properties and mappings still need to be resolved, particularly around allocation characteristics and mapping control-plane SNPs to corresponding model elements.
