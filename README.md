# ProspectLive

ProspectLive helps nonprofit fundraisers understand a donor's history of charitable giving. This plugin lets Claude search ProspectLive's gift records, which come from published sources such as nonprofit annual reports and donor lists.

Give Claude a donor's name and it shows the gifts on record: the recipient organization, the amount or range, the year, how confident the match is, and a link to the source document when there is one.

## What you can ask

- "What are the largest gifts on record from Michael Bloomberg?"
- "Show Michael Bloomberg's gifts to education organizations."
- "Has Mark Cuban given to any health nonprofits, and when?"

## What's included

- **The ProspectLive connector**, with one read-only tool, `search_gifts`.
- **The gift records skill**, which teaches Claude when to search, how to present the records clearly, and how to be careful with people who share a name.

## Getting started

You need a ProspectLive account with API access. After you add the plugin, connect ProspectLive and sign in with your account. See the [setup guide](https://app.prospectlive.ai/docs/mcp) for details.

Searches count toward your organization's API limits.

## Good to know

- Results match a name, not a verified identity, so they can include other people with the same name.
- The plugin does not return contact details or estimate anyone's wealth.
- It cannot make donations or change anything in your account.

## Your data

When you ask about a donor, Claude sends the search details, such as the donor's name and any address or spouse you gave, to ProspectLive at `api.prospectlive.ai`. The plugin sends data nowhere else, and it installs and runs no code on your computer. See the [privacy policy](https://www.prospectlive.ai/privacy) and [terms](https://app.prospectlive.ai/terms).

## Support

Visit [ProspectLive support](https://app.prospectlive.ai/support) or email support@prospectlive.ai.

## License

The plugin's files are available under the MIT License. The license does not cover the ProspectLive name and logo, the ProspectLive service, or its gift records.
