- [ ] Use settings.json instead of config.json for copilot, add:

"allowedUrls": [
  "https://docs.github.com"
],

- [x] Shorten SYSTEM.md? Considering LLM's have evolved rapidly lately also
      the harnessing, perhaps some of our detailed instructions are not
      helpful and potentially even confusing.

- [x] Should some of our instructions be converted into skills, for example
      instructions for git committing?

- [x] Move path specific instructions to rules. See
      https://code.claude.com/docs/en/best-practices,
      https://code.claude.com/docs/en/memory#path-specific-rules. Note that
      this applies to specific types of files, e.g. *.py, *.el etc.

      Decision: Keep the language sections in `SYSTEM.md`. They are short,
      and no path-specific format works for every LLM in use, since Codex
      and Gemini CLI cannot scope instructions by file type. Moving the
      sections would mean losing them there or maintaining a second copy.

- [x] Quote code identifiers with backticks in the Markdown files, following
      the convention applied in the `tdm.anonymization.python` project
      (commit b6eb225, "TODO.md: Quote code identifiers with backticks",
      with its `TODO.md` as the worked example). Filenames, paths,
      functions, classes, variables and constants are quoted; field and
      column names stay unquoted in any case style. `README.md` carries most
      of the unquoted identifiers.
