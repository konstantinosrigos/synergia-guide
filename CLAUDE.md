# synergia-guide

End-user how-to guide for Synergia (MkDocs Material + mkdocs-static-i18n), published to GitHub Pages at docs.thesynergy.network.

- Every page exists twice: `docs/en/<page>.md` and `docs/nl/<page>.md`. Change both.
- Use the exact button and tab names from synergia-web `messages/en.json` / `messages/nl.json`. Users see "challenge" ("uitdaging"), never "topic".
- Plain, short sentences: readers are not technical.
- Build check before saying something is done: `NO_MKDOCS_2_WARNING=1 mkdocs build --strict`.
- Screenshots only from demo data (invented people). Never commit secrets.
