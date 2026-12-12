# Source-less impact map

Read this when the planned entry point or flow does not exist yet, from
`SKILL.md`'s `## Trace and record the impact` step 5 or a map refresh.

Do not invent current callers or trace nonexistent symbols. Keep the same
fields and write
`Entry: no existing source; planned entry: <design file + symbol>` and
`Flow: no existing flow; planned flow: <design flow>`. Use planned files,
effects, and checks only when the written design specifies them. Before joint
approval, label those planned values `pending approval`; planning and
estimation may use them, but implementation still requires approval. Write
`not specified in design` for unknown planned behavior; do not present a
planned map as a source trace.
