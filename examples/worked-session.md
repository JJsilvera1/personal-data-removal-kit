# Worked session

This example uses fictional people, organizations, and reserved web domains. See the [private JSON export](case-v1.json) and the [spreadsheet view](case-tracker.csv).

1. Morgan is in Oregon and wants to review exposure from people-search sites and old usernames. The assistant asks for a name and former city first. Morgan shares a public handle. The assistant proposes a second spelling, gets permission to look it up, and finds a possible profile. It asks whether Morgan used that handle before linking the profile to the case. Morgan has not answered yet.
2. Morgan confirms a directory listing using a former city and chooses public suppression. The assistant previews the official form, exact listing URL, and reply email. Morgan approves those fields. After the form sends a confirmation email, its link returns Morgan to a blank form. The request stays at `awaiting_confirmation`. The assistant records the failure, drafts a manual follow-up with the ticket reference, and asks Morgan to review it before sending.
3. A second site blocks the check. Its visibility is `unable_to_verify`. The assistant leaves the case in the action queue with the official manual route and does not retry around the block.
4. A third broker replies that it found and deleted the matching records. The assistant records `broker_confirmed_deletion`. A separate visit to the previously confirmed listing returns the publisher's listing-unavailable page. The listing is marked `no_longer_visible` with the date checked.

With no browsing or email tools, the same workflow uses pages, screenshots, and replies supplied by Morgan. The assistant only records what those materials support and gives Morgan the official link, exact fields, and draft to use directly.

To resume, start a fresh chat with the main prompt and your redacted export. Ask for the unresolved username question, the draft for the confirmation loop, and the due or upcoming rechecks. A broker's receipt or generic ticket closure keeps the request open for verification.
