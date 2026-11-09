### Attendees (according to the recording)
* Nigel Davis
* Arturo Mayoral
* Gabriele Galimberti
* Jonathan Sadler
* Kishore Kumar

### recording
https://zoom.us/rec/share/F58dYhKa3F9pi0Z8RCaXXI8DAYXqfE4PIYf5lE0Ar28cOGfl2Td5Tw2AhAp4UteW.p-onYJDfgA6O38g_

### OAM / OTN YANG Augmentation
- Kishore raised a question about OTN-specific attributes appearing in the Digital OTN UML but not directly in the OAM UML/YANG.
- Nigel explained that this is expected **standard YANG augmentation behavior**:
  - The OAM model defines the core OAM structures.
  - Technology-specific modules such as OTN and Ethernet augment those structures externally.
  - The OAM UML/YANG therefore does not directly contain or know about those technology-specific properties.
  - When an OAM service is retrieved, the resulting JSON is conformant with the OAM model plus all applicable augmenting YANG modules, so the OTN properties will appear in the response.
- Clients do not need to retrieve the augmentations separately. The returned data structure and YANG hierarchy identify where the technology-specific content originates.
- Nigel noted that an OAM service can potentially contain a mixture of OTN, Ethernet, or other technology-specific augmentations since the augments are not mutually exclusive.

### TAPI Capability Modeling
- The discussion highlighted a broader limitation in TAPI: it does not currently provide a sufficiently rich specification language to describe exactly which combinations of properties, profiles, and services a provider supports.
- This means the interface can allow requests that appear syntactically valid but cannot actually be delivered because of capability, capacity, or implementation constraints.

### Profile Identification / Application
- A simple profile classification such as `analog` or `digital OTN` was considered too coarse.
- Nigel suggested moving toward a **profile application/specification** concept:
  - Initially provide a human-readable application/usage label.
  - Eventually add a reference to a richer capability/specification definition.
- This would allow profiles to describe their intended application more precisely, for example a profile applicable only to particular transponder or amplifier types.

## Issue Review
- Nigel and Kishore reviewed several outstanding TAPI issues.
- Kishore agreed with the proposal for **issue 685** and will add comments and conclude the issue.
- Several issues remain dependent on Nigel's updates or Roshan's feedback.
- Nigel asked Kishore to move issues he agrees with to a `ready for review` state where possible.
- Kishore reported possible repository permission/label-management problems and will investigate.
- Nigel confirmed one issue is already addressed in **2.5.2** and the **2.7 drafts** and closed it.
- **2.6 will not be updated**, with 2.7 effectively superseding it for this work.

## Backward Compatibility
- Kishore requested the previously presented diagram showing TAPI version evolution and backward compatibility.
- Nigel suggested creating a formal **2.7 issue** requesting publication of the backward-compatibility chart.
- Kishore agreed to create the issue.

## Actions
- **Nigel**
  - Continue addressing outstanding model/issues.
  - Review the existing specification-reference structure for possible reuse in profile application modeling.
  - Follow up on issues requiring clarification from Roshan.

- **Kishore**
  - Comment on and conclude issues where Nigel's proposal is acceptable.
  - Complete issue 685.
  - Check whether repository labels/status can be updated.
  - Create a 2.7 issue requesting publication of the TAPI backward-compatibility chart.

- **Roshan**
  - Provide feedback/clarification on outstanding OAM Job Service-related issues.
