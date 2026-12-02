# LongevityMate plugins

Find reviewed LongevityMate guides from your assistant and open your blood
results, reports, My Plan, PDF upload, or Mate in LongevityMate.

## Install in Codex

With a current Codex CLI, add the marketplace and install LongevityMate.

```sh
codex plugin marketplace add LongevityMate/agent-plugins
codex plugin add longevitymate@longevitymate
```

If you already added the LongevityMate marketplace, run
`codex plugin marketplace upgrade longevitymate`, then install LongevityMate
using the second command above.

Open a new chat and ask **“Open my blood results in LongevityMate”** or
**“Find LongevityMate’s guide to psyllium and show its sources.”** The included
setup skill can check that the tools work in your chat. This installation uses
the LongevityMate marketplace in Codex.

## Connect another MCP client

Use Streamable HTTP with no authentication:

```text
https://longevitymate.com/api/mcp/member
```

The server provides `search_library`, `get_library_item`, and
`open_longevitymate`. The last tool returns a link for you to open and sign in
on LongevityMate if needed. To upload a PDF, choose **Add New Results**, then
**Upload Lab File** on the linked screen.

## Sources and privacy

The plugin returns public source links, publication dates, and relevant cautions.
A new edition may be temporarily unavailable while its review is in progress.

Use general topic phrases and keep private records, files, and sign-in codes
in LongevityMate. The hosting provider may process request metadata for abuse
prevention. Your assistant provider handles the conversation under its own
privacy terms.

[Setup guide](https://longevitymate.com/agent) · [Library](https://longevitymate.com/learn) · [Privacy](https://longevitymate.com/privacy) · [Terms](https://longevitymate.com/terms) · [Support](mailto:hello@longevitymate.com)
