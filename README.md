[README.md](https://github.com/user-attachments/files/36274252/README.md)
# Policy-Compare-Prompt
A public copy of the AI prompts used to create the Policy Compare database for public scrutiny and accountability. 
# Policy Compare: how it works, in the open

This repository holds everything needed to check how Policy Compare
collects party policies and turns them into the neutral commitments shown
on the site.

| What | Where |
|---|---|
| The exact instructions the AI follows | `prompts/` |
| Every page collected for each party | `link_lists/` |
| How results are ordered on the site | `ordering.md` |
| Plain-language search equivalents (e.g. "pokies" finds "poker machines") | `search_synonyms.json` |

The same tool, with the same instructions, is run on every party's pages.
If something on the site doesn't match a party's own words, please raise
an issue in this repository.

*(This file is copied here by the site's publish script. Edit the copy in
the site's `transparency/` folder, not this one.)*
