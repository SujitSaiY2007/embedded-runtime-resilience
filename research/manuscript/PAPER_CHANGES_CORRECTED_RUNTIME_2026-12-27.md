# Paper changes needed for the corrected runtime

These changes follow from the [corrected K.10 run](../audit_runs/20261227_corrected_runtime/README.md). The Word and PDF manuscript has not been edited.

| Place | Current statement | Change |
| --- | --- | --- |
| Abstract | P0 and P1 left the episode active in two families, P2 and P3 in four | P0 and P1 leave it active in none, P2 and P3 in two (CF05, CF06) |
| Abstract | Differences are confined to three families and partly driven by a defect; "A corrected comparison is not established" | Report the corrected comparison. The CF07 difference disappears; in CF04 only the reported outcome differs |
| Section 1, scope note | The frozen campaign does not show whether the CF04 and CF07 differences survive | State that the episode-closure difference does not survive |
| Table 2 | Differences in CF04, CF05 and CF07 | CF05 and CF06, against P2 and P3 only |
| Section 4.5 | Release into a full queue aborts or writes past the array; admission returns `OUTCOME_STALE_REF` after 255 uses of one slot | Describe both as corrected: `OUTCOME_QUEUE_FULL`, and exhausted slots skipped until `OUTCOME_SLOT_FULL` |
| Section 6, reproduction steps | Commit 982dad1 and the frozen table | Cite the corrected commit and data folder |
| Section 7.1, Fig. 5 and Table 6 | Frozen results | Replace with the corrected results, or show both |
| Section 8 and Table 10 | Closing the episode "would probably narrow" the differences; "P4 closes all 16 episodes" | Replace the hypothesis with the measured result, and add that P0 and P1 also close all 16 |
| Section 9 | Original raw outputs are missing | Point to the committed raw data for both runs |
| Section 10 | P4 "avoided two failure paths that simpler variants reach" | One path remains: repeated recovery faults without an attempt limit, in P2 and P3. Remove the corrected campaign from next steps |

The hardware comparison ran on the earlier runtime and has not been repeated. The paper should say so.
