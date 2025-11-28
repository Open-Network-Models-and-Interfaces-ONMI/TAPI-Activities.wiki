# Original Issue
[Add pagination support to TR‑547 reference implementation agreement.](https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/issues/651)

# Discussion Slides

[ContributionsForDiscussions/onmi2025.RJ.001_TAPI_pagination.pptx](https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Activities/blob/main/ContributionsForDiscussions/onmi2025.RJ.001_TAPI_pagination.pptx)
# Notes from the discussion

1. Offset-based paging is preferred over cursor-based paging
1. The list of URIs in slide 10 needs to be verified. There may be missing URIs based on newly added use cases
1. Preference is to avoid including the “meta data” in the JSON response body
   1. Note: we could include same/similar meta information as custom http response headers
1. The server needs to have a consistent mechanism for how it will sort/order the objects in paged retrievals
   1. The exact sort order could be left to the choice of the server
   1. However, the same ordering mechanism should be maintained across all GET calls for a list, even after server restarts
1. While a client is doing paged retrievals of a list, new entries may get added or existing entries may get deleted to/from the list in the server
   1. The client will need to listen to corresponding notifications and reconcile them
   1. Clients have to do this anyway even without paged GETs - there's nothing new here.

# Potential next steps (if there is agreement)

1. Introduce paged GETs as an _experimental_ and _optional_ feature in TR-547 for TAPI 2.7
   * Add a sub-section under "6.1 Topology and services discovery" to explain the use of pagination.
   * This should include a generic sequence diagram to explain the flow using "offset" and "limit" query parameters.
   * No _metadata_ in the responses.
   * No changes in the UML or YANG models.
   * Review the table in slide-10 against currently defined use-cases in TR547 and arrive at a list of URIs for paginated GETs.
     * Add this as a new table under "Table 8: Minimum subset required of TAPI RESTCONF Data API" in TR-547 and mark them as optional.

Added an edited copy of TR547 document for review: [TR-547-TAPI Reference Implementation Agreement_v3.3-RJEdits.docx](https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Activities/raw/refs/heads/main/ContributionsForDiscussions/TR-547-TAPI%20Reference%20Implementation%20Agreement_v3.3-RJEdits.docx)