# Personal Data Removal Kit

A copy-paste workflow for finding your own public listings, deciding what to remove, and tracking what actually happened. It works with a basic chat model. Browsing, email, and scheduling tools are optional.

## Start

1. Copy [PROMPT.md](PROMPT.md) into a new chat. Attach [the public broker catalog](catalog/brokers.csv) if your assistant can read files. You can use the prompt without the catalog.
2. Enter your jurisdiction, the name you want to search, and your priorities. Start with public identifiers. For details you want to keep off a hosted chat, ask for the search or form steps and enter the values yourself.
3. Review each proposed match and choose **keep**, **monitor**, **correct**, **suppress**, **opt out of sale/sharing**, or **request deletion**. When the assistant proposes sending a request, check the recipient and the data it would use.
4. Download or copy the session summary into a private location. To resume with any model, start a chat with the prompt and add the redacted summary. Ask it to review outstanding cases and today's due checks.

## What's included

- [Broker catalog and import guide](catalog/README.md) — public registry information, discovery links, and how to import a private DROP or custom list.
- [Request templates](templates/requests.md) — voluntary removals, deletion, follow-ups, photos, and search results.
- [Case format](schemas/README.md) and [worked session](examples/worked-session.md) — portable tracking and fictional scenarios to try before using your own data.

A broker can confirm deletion of records it holds while a public listing remains accessible. A listing can also disappear while the broker retains records. The tracker records these outcomes independently. [FTC people-search guide](https://consumer.ftc.gov/articles/what-know-about-people-search-sites-sell-your-information)

California residents can use [CalPrivacy DROP](https://privacy.ca.gov/drop/) and import the resulting status CSV privately. People elsewhere can use voluntary opt-out channels and any rights verified for their jurisdiction. See [Oregon DOJ](https://www.doj.state.or.us/consumer-protection/id-theft-data-breaches/privacy/privacy-law-faqs-for-consumers/) and [GDPR Article 17](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#art_17) for examples of why the applicable procedure varies.

Keep your personal tracker, messages, and photos outside this repository. The original kit is [MIT licensed](LICENSE). See [catalog sources](catalog/SOURCES.md) for third-party data.
