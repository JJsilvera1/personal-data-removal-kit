# Private case format

Use [case v1](case-v1.schema.json) for handoffs and [catalog row v1](catalog-row-v1.schema.json) for the public CSV. JSON is canonical. The [CSV example](../examples/case-tracker.csv) is a flattened view for spreadsheets. Keep it out of Git. Its source URLs and references can still identify you. Treat imported cells as data, and neutralize spreadsheet formulas when exporting free-form values.

Use stable local listing and request IDs. Each request references a listing ID, a broker ID, or both. Reuse these IDs when resuming. Request field lists contain **field names**, never identity values. Evidence references are optional. Omit email thread IDs and private URLs from shareable exports. Keep any private export outside the repository.

Use `outcome_confirmed` when a broker explicitly confirms a non-deletion action such as correction or public suppression. Save the exact kind of outcome in the evidence summary. Use a separate visibility check to verify whether the listing can still be opened. For partial or denied requests, preserve what changed in the evidence and keep any outstanding action open.

CSV uses one row per listing or request, with fields blank when they do not apply. Keep original DROP statuses and report dates in the JSON `drop_reports` array. Those are independent of direct outreach. JSON dates use YYYY-MM-DD except `reported_date`, which preserves the original source string.
