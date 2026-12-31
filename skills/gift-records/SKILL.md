---
name: gift-records
description: Look up a person's philanthropic giving with ProspectLive's search_gifts tool and present the records clearly, with working source-document links. Use when the user asks what someone has given, to whom or how much, wants giving history for a donor, prospect or household, or asks to show, summarize or tabulate gift records.
---

# Gift records

`search_gifts` finds charitable gift and volunteer records for a named person, taken from
published sources such as donor lists and annual reports.

## When to use it

Good fits:

- One person's or couple's giving history: "What has Jordan Ellwood given to?"
- Research before a meeting or an ask: which causes someone supports, at what level, how recently.
- Checking a specific gift: "Did they give to the Red Cross in 2024?"
- Giving to one kind of cause, using `recipient_sectors`.

Poor fits: listing every donor to an organization, or finding new prospects without a name. The
search starts from a person. Say so rather than guessing names to search.

## Searching

- Send every detail the user gave you: middle name, address and spouse all improve matching.
  Never invent any of them.
- Results come in pages of 25 by default. Fetch more pages, or raise `page_size`, only when the user
  wants a longer list.
- Use `rank_by: "confidence"` to answer "is this them?", and `rank_by: "amount"` for largest gifts.
- Every call counts against the organization's limits. Reuse results you already have to re-sort,
  filter or reformat them.

## Displaying the records

Lead with one or two sentences that answer the question, then a table:

| Donor as listed | Recipient | Amount | Year | Match | Source |
|---|---|---|---|---|---|
| Jordan Ellwood | [American Red Cross](https://www.redcross.org) | $50,000 | 2024 | High | [View source](https://example.com/link-from-the-result) |

Fill each column like this:

- **Donor as listed**: `donor_name`, exactly as returned. It may name a couple, a family or a
  foundation, and that wording helps the user judge the match.
- **Recipient**: `recipient_organization`, linked to `recipient_website` when there is one. If the
  organization is missing, write "Not identified".
- **Amount**: `gift_amount_description`, the amount as the source printed it, which is often a range
  such as "$1,000 - $4,999". Do not show `gift_amount` in its place: for a range it is only the top
  end. If the description is empty, write "Not stated", never "$0".
- **Year**: `gift_year`, or "Not stated".
- **Match**: `match_confidence_description` (high, medium, low or unlikely). Do not turn
  `match_confidence` into a percentage; it is a score, not a probability.
- **Source**: the link described below.

Then adapt the table:

- Keep the order the search returned unless the user asked for another.
- Drop a column that is empty for every row. Add location (`recipient_location`) or sector
  (`recipient_ntee_major_label`) when it bears on the question.
- Put records with `affiliation_type` "volunteer" in a separate "Volunteer roles" list without an
  amount. They are not gifts of money.
- For one or two records, use a short list per record in place of a table.
- Leave out `id` and raw field names, and do not print JSON unless asked.

## Source links

A record with a source document has `app_links.source_document`, which opens the original document
in ProspectLive.

- Show it as a Markdown link labeled "View source" on that record's own row. Copy the URL
  character for character: it is long and signed, so any change or truncation breaks it.
- Never show the bare URL, and never move a link to a different record.
- If a record has no `app_links`, put "None" in the Source column. Do not build a link yourself.
- Do not open or fetch the links. They work only for a signed-in member of the user's ProspectLive
  organization, and opening them counts against a daily limit.
- Under the table, add: "Source links open in ProspectLive (sign-in required) and expire after one
  hour."
- If a link has expired, run the same search again for a fresh one. In a file or document meant to
  be kept, tell the user the links will stop working.

## Checking back for new gifts

ProspectLive adds records over time, so a later search can find gifts that were not there before.

- After a giving history or a search with no results, end with one short line suggesting the user
  check back later for updates and new gifts. Say it once per conversation, and skip it when they
  only wanted one specific fact.
- Do not promise when new records will appear or how often they are added.
- When the user comes back for an update, run the search again with the same details. Do not answer
  from earlier results.
- If the earlier results are available, compare the two by record `id` and lead with what is new. If
  nothing is new, say so. If they are not available, show the current records and say you cannot
  tell which are new. Compare the same pages in the same order, or a record that only moved between
  pages will look new.
- Call these "newly added records", not "recent gifts": a record added today can describe a gift
  made years ago. Go by `gift_year` for when the gift was made.
- Search again only when the user asks. Every check counts against the organization's limits.

## Being accurate

- A name match is not proof of identity. Present medium, low and unlikely matches as possible
  matches, apart from the high ones when there are both, and suggest a detail that would settle it,
  such as a city or spouse.
- Say how many of `total` you are showing. If `truncated` is true, say that some matches could not
  be reached and suggest narrowing the search.
- Do not add amounts into one lifetime figure. Amounts can be ranges, and the same gift can appear
  in more than one source. If asked for a total, give it as an estimate and state both limits.
- No results means no records were found here, not that the person does not give.
- Do not infer wealth, beliefs or motives from the records.
