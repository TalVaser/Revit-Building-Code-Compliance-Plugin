<p align="center">
  <img src="logo.webp" width="108" alt="Building outline with a check mark">
</p>

# Automated building code compliance checking in Revit

This Autodesk Revit add-in is being developed to check building models against selected Israeli building regulations as architects edit the design. The goal is to report potential violations inside Revit, with the affected element, measured value, required value and source clause.

## Proposed architecture

The design separates **rule preparation** from **model evaluation**. A large language model (LLM) translates regulatory text into structured fields. Deterministic code uses those fields to check model data, so editing an element does not require another LLM request.

```mermaid
flowchart TD
    A[Regulatory clause] --> B[LLM extraction]
    B --> C[Structured rule]
    D[Revit model change] --> E[Changed element IDs]
    E --> F[Revit API extraction]
    C -->|Required properties| F
    F --> G[Element snapshot]
    G --> H[Deterministic checker]
    C -->|Conditions and thresholds| H
    H --> I[Results panel in Revit]
```

## From a model edit to a warning

1. **Detect changes.** Record added, modified and deleted element IDs. Remove findings for deleted elements and queue the remaining IDs for evaluation.
2. **Select rules.** Match each element to candidate rules by category. Use each rule’s input fields to decide which parameters or geometric measurements to extract.
3. **Build a snapshot.** Read the required values in a supported Revit API context. Normalize units and copy the values into plain .NET objects with an element ID and revision number.
4. **Evaluate the snapshot.** Check applicability before comparing measurements. Keep missing inputs separate from failed comparisons.
5. **Update the panel.** Match each result to its element and rule. Discard results from superseded revisions, replace existing warnings and clear resolved findings.

### Threading and incremental updates

The proposed implementation keeps Revit API calls on the main thread in a valid API context. Background workers operate only on copied data. Live Revit objects such as `Document` and `Element` stay on the Revit side of that boundary.

Revision tracking matters when two edits arrive close together. If a door changes from 750 mm to 850 mm while the first check is running, the older result must be discarded even if it finishes last.

The initial design focuses on directly changed elements. A wall move can also affect a room’s area. Rechecking that room requires identifying the dependency between the wall and the room, which is a separate step from collecting changed IDs.

## Example rule and evaluation

The following JSON illustrates how a minimum clear opening width rule could be represented. The schema, threshold and clause reference are examples.

```json
{
  "ruleId": "DOOR-WIDTH-001",
  "source": "Demo § 2.1",
  "category": "Doors",
  "measurement": "clearOpeningWidth",
  "operator": ">=",
  "threshold": 800,
  "unit": "mm"
}
```

For **Door 203A** on Level 2, the checker compares the clear opening width with the threshold in millimetres. A nominal door width alone does not establish the clear opening.

| Input | Result | Panel update |
| --- | --- | --- |
| 750 mm | Violation | Show a 50 mm shortfall and link to Door 203A |
| 800 mm | Pass | Clear any previous warning for this rule |
| Clear opening unavailable | Indeterminate | List the missing measurement under **Missing data** |
| Element outside the rule’s category | Not applicable | Skip the comparison |

The proposed panel uses the element ID to locate the door in the model and the rule ID to retrieve the source clause. Keeping both identifiers allows multiple findings on the same door to be updated independently.

## Showcase · Door 203A

In this Revit mockup, **Door 203A** has a clear opening of **75 cm**, 5 cm below the example minimum. **Locate in model** highlights the door on Level 2. Once the architect widens the opening, the warning clears.

![Revit mockup showing the width warning, the highlighted door, the type edit and the cleared results panel](door-203a.gif)
