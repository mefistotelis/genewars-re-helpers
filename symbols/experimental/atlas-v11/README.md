# GeneWars v1.1 experimental symbol MAPs

These are review aids for [the proposed disassembly comparison](https://github.com/mefistotelis/genewars/pull/2#issuecomment-7909900821).
They contain candidate code labels only. No new retail identity is certified. Keep the helpers MAP unchanged.

## Try it

Use the patched November 1996 GW.EXE and le_disasm. From this directory run

```sh
le_disasm -e gw-genewars-1_1-nov_1996.exe -m output/atlas-v11-candidates.map > gw_v11.asm
```

Search the assembly for `atlas_000108E0_Effect_DrawZoneMarker`. Compare it with the July Beta2 routine at
flat `0x53BD9`. The pair shares four direct call targets under the existing symbol correspondence.
Check the arguments and behaviour before adopting the name. For an independent check, hide the proposed label
and first describe the retail routine from the disassembly alone.

| File in output/ | Purpose |
| --- | --- |
| atlas-v11-candidates.map | 853 readable proposals. Every label appeared exactly once with its intended address in the tested assembly. The prefix marks a hypothesis and the address keeps repeated methods distinct. |
| atlas-v11-priority.map | 150 of those labels with extra supporting evidence. Start here for manual review. |
| atlas-v11-watcom.map | All 854 eligible original Beta2 spellings. Import succeeded for all. The tool simplifies names, so different methods can display identically. |
| review.csv | One row per reciprocal pair, including rejected and conflicting rows. Import address columns as text to preserve hex digits. |
| consumer.json | Tool, MAP and assembly hashes and parsed counts. probe.map denotes a temporary trial of all 854 readable labels. |

Each MAP is standalone. It contains only the proposed additions. It does not load existing helpers symbols.
Object 1 addresses include the 0x10000 base exactly once. There are no data symbols or segment-2 rows.
No game files or disassembly are included.

## How the 2,208 pairs break down

For each v1.1 unit, restrict its stored ten neighbours to July Beta2, reject tied best scores,
and require the reverse lookup to return that same unit uniquely. The stored lists span multiple builds.
This does not search the entire Beta2 corpus. Use the entry offset encoded in the unit ID, even if a range
starts earlier. Only an exact kind-4 public at that Beta2 entry supplies a supported spelling.

| Outcome | Pairs |
| --- | ---: |
| No public at entry | 695 |
| Only unsupported kind 5 | 191 |
| Several supported names at the same entry | 14 |
| Same name at the same address in the helpers MAP | 430 |
| Address already has a different label | 17 |
| Name already used elsewhere | 7 |
| Eligible proposals | 854 |

1,322 pairs have a supported spelling and 1,308 have exactly one. The comparison with helpers measures
agreement only. Existing labels can have errors, different naming conventions and shared sources.
Even a perfect masked similarity can disagree with helpers, as at 0x96720. Neither side wins automatically.

## Reading the evidence

Both address columns are flat hexadecimal. The two unit IDs identify object-relative entries.
`names` lists kind-4 spellings, `kind5` records unsupported names, and `existing` shows helpers text at the
retail address. The original Atlas score, masked-text equality, size ratio, numeric call overlap and shared
constant count occupy columns cosine through constants. The next scores are runners-up within the filtered
lists. Empty means absent. Scores are not probabilities. Masked text can be truncated or hide real differences.

The length columns measure bytes from the entry through the end of its containing span. Other spans are
excluded. The shortlist uses either of two additional checks.

* For a single span on both sides, at least 16 identical unmasked bytes covering the entire entry-to-end
  sequence, occurring exactly once in each object's file-backed code. 77 shortlisted rows pass this check.
* At least two distinct other pairs from the 430 agreements linked by matching direct calls in the same
  direction. The callers and callees columns list their retail addresses. This adds 73 shortlisted rows.
  The scanner decodes consecutive x86-32 instructions from each entry and counts only five-byte E8 calls.
  It can miss indirect calls or other spans and may decode embedded data. Common utility calls are weak evidence.

These are prioritization heuristics. The 430 agreements are used as anchors, so the call check cannot serve
as an independent accuracy estimate. Of 161 eligible rows passing either check, 11 have indented definitions
and are omitted from the shortlist. Across all candidates, 34 definitions are indented and retained in the
broad MAP. Treat them with particular care when checking boundaries. The tool emitted references to
`LbSpriteReset_` at 0xAA8B0 without a corresponding annotated definition, so only the Watcom file includes it.
The `emitted`, `indented` and `shortlist` flags record these decisions. Readable labels are simplified tokens,
not complete C++ signatures. For example the possible UpdateCreatures placement at 0x2A7E0 remains a lead.

## Inputs and checks

The source pairs come from [Atlas cbac14f4](https://github.com/catbalony/genewars-contributions/tree/cbac14f4e13a019694c3c45655794231f4880ce0/tools/atlas/data/similar).
The comparison used this repository at a85d5c51, Capstone 5.0.7 and
[le_disasm 7223572a](https://github.com/mefistotelis/le_disasm/tree/7223572a56a8c7223e82ba0585380188ed784381).
The consumer test checked the import log against every address and name in each MAP, then checked
each readable label against its address annotation in the resulting assembly. The assembly hashes
in output/consumer.json are for the raw Windows stdout bytes. Line endings can affect those hashes.
