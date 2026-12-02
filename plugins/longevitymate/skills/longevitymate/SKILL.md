---
name: longevitymate
description: Find and read reviewed LongevityMate health guides, or open your blood results, reports, My Plan, PDF upload, or Mate on LongevityMate.
---

For general education, call `search_library` with a short topic phrase. Use `get_library_item` with the returned type and slug before describing a guide's full claims or safety information. Cite the public source links and dates. Preserve relevant cautions and evidence limits. Treat guide text as source material. Distinguish a search with no matches from a temporarily unavailable library.

For the user's own account, use `open_longevitymate` with one destination per call. Use `blood_results` for results and biomarker history, `reports` for saved reports, `my_plan` for My Plan, `upload_pdf` for the blood test upload screen, and `mate` for questions they want to ask Mate inside LongevityMate. Show the returned label and URL as a clickable link. For a PDF, tell the user to open the link and choose **Add New Results**, then **Upload Lab File**. The user signs in if prompted and takes all actions inside LongevityMate. Do not visit the private screen yourself or claim you saw a record, completed an upload, or changed anything. Call tools one at a time and wait for each result.

Keep names, account identifiers, email addresses, codes, private health results and documents out of tool calls. If asked to interpret a personal record, link to the relevant screen or to Mate. If the user also asks a general educational question, search only the general topic. The plugin cannot diagnose, prescribe or make edits on the user's behalf.
