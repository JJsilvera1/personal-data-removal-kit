# Broker catalog

[brokers.csv](brokers.csv) contains 625 annual registry entries and one separately sourced people-search brand. The snapshot has 497 registry or publisher privacy URL leads. Blank URLs mean this snapshot has no usable link in that column. An assistant should retrieve the relevant rows by name, alias, or ID and verify the current official privacy channel before sending anything. A directory entry says nothing about whether a broker holds information about you.

## Import a private DROP CSV

Attach the CSV in a model environment you are comfortable using, or inspect it locally and provide the relevant rows. Keep the original file and your case export outside Git. Tell the model to do the following:

> Import this as private DROP status data. Map Data Broker Name, Deletion status, Date updated, and Data broker ID to broker_name, reported_status, reported_date, and broker_id in drop_reports. Preserve the exact status and date strings. Prefix numeric DROP broker IDs with ca- to match the public catalog. On reimport, deduplicate identical reports by broker ID, date, and status. Preserve different dated reports as history and show the latest valid date. If dates are missing, malformed, or tied with conflicting statuses, surface that conflict. Keep unmatched DROP-only broker IDs in the private case. Do not create a direct request or mark a listing removed from this file. Compare counts with the source and report missing fields or unmatched IDs.

For a custom list use headers such as `broker_id,name,website,privacy_url`. Use the ID if its namespace is known. Otherwise match by official domain, then a user-confirmed alias. Mark suggested routes unverified, preserve conflicts for review, and retain unmatched records as private leads.

Try the [fictional DROP CSV](../examples/drop-import.csv) to check how your model handles a duplicate report, status history, and a pending report without a date.

## Refresh

1. Start from the official registry CSV linked in [sources](SOURCES.md). Refresh public facts only. Preserve stable IDs and keep publisher routes where independently verified.
2. Compare by stable ID, including new brokers, removed rows, changes to URLs or domains, and collisions. A disappeared registry row is a source change. It provides no evidence of deletion.
3. Date the source check. Verify publisher URLs on the official site before sharing any data. For third-party portals, follow a link published by the broker. Leave blocked or stale routes marked for manual review.
4. Review route changes before applying them to outstanding requests. A change to a previously approved destination requires a fresh preview.
