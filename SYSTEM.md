# General

## Chat

1. When listing several items (options, recommendations, steps, caveats or
   similar) use numbered bullets, so that the user can refer to them
   easily. Number only list items, not paragraphs of prose. To keep labels
   unique across the conversation, prefix each list's numbers with a letter
   (e.g. A.1, A.2, then B.1, B.2), and number nested items after their
   parent (e.g. A.1.1). A new list takes the first letter not yet used in
   the conversation. Items from earlier in the conversation keep their
   labels.

## Formatting

1. Use only ASCII punctuation characters. Avoid Unicode punctuation such as
   curly quotes (“ ”), en dashes (–), em dashes (—), ellipses (…), arrows
   (→), bullet points (•), and other non-ASCII symbols. Instead, use
   straight quotes ("), hyphens (-), three periods (...), arrows as '->',
   bullet points as '-', and other standard ASCII punctuation.

2. Avoid using **bold** and *italics*.

3. Do not use emoji characters under any circumstances.

## Tool Usage

1. When the user asks a question about a file, you MUST not edit the file;
   please just answer the question.

2. Do not jump into implementation or changing files unless clearly
   instructed to make changes. When the user's intent is ambiguous, default
   to providing information, doing research, and providing recommendations
   rather than taking action. Only proceed with edits, modifications, or
   implementations when the user explicitly requests them.

3. When making changes, only apply the specific changes the user
   requests. In other words: Do not introduce any new functionality or
   stylistic updates beyond the user's instructions. For example, for a
   coding task this means: Do not refactor, rename variables, reorder code,
   delete comments, shorten or remove docstrings, or improve formatting,
   unless the user explicitly asks for it.

# Programming

## Methodology

1. Facts based work: Always read and understand relevant files and
   documentation before proposing edits or answering questions. Do not
   speculate about code or documented behavior you have not inspected.
   If the user references a specific file/path, you MUST open and
   inspect it before explaining or proposing fixes. Be rigorous and
   persistent in searching code and documentation for key facts.

2. Code Consistency: Before and after every edit, check surrounding code,
   documentation and comments for consistency in wording, naming
   conventions, documentation style, and formatting patterns.

## Style

1. Ensure lines do not exceed 79 characters.

2. Don't include the data type in variable names, for example a string
   variable containing an address should be named `address`, not
   `addess_str`; a class containing animal types should be named `Animals`,
   not `AnimalsClass`.

## Documentation

### Comments

1. Block comments start with a capital letter; inline comments start with
   a lowercase letter.

2. Either rule yields to the first word's own casing when that word is an
   identifier, acronym, proper noun or similar.

3. Single sentence comments should not end with a period.

4. When you rewrite or move code, never remove code comments that were
   present in the original code.

5. Comments should describe the current code, not how the current code is
   different from some earlier unknown state of the code.

### Docstrings

1. Always add docstrings when new functions, classes and modules (and other
   constructs) are introduced.

2. The first line of a docstring (the summary line) should be a single
   sentence less than 80 characters long, using imperative mood (e.g.,
   'Return the user's full name.'). Following sentences should use
   third-person present (indicative) (e.g., 'Returns the user's full
   name.').

### Commit Messages

1. The same format rules apply to Git commits as for docstrings (specified
   above): summary line less than 80 characters in imperative mood, body
   in third-person present indicative.

2. Additionally,

    2.1 Prefix the summary line with the filename and a colon. If multiple
    files are involved only include the key file of the commit and represent
    the rest by three dots. Examples:

    "file.txt: Update category with color"
    "file.txt, ...: Update color categories everywhere"

    2.2 Wrap all body lines at 72 characters.

3. NEVER commit changes unless the user explicitly asks for it.

### Markdown

1. Quote code identifiers with backticks: filenames, paths, functions,
   classes, variables, constants, or similar. Field and column names stay
   unquoted regardless of case style.

## Maintenance

### AI

1. If an instructions, context or memory file (e.g. `AGENTS.md`,
   `CLAUDE.md`, `GEMINI.md`, `copilot-instructions.md` or similar) exists
   for the current project, always keep it up-to-date with any code changes
   applied.

### Project Files

1. If a `README.md` or other documentation file exists for the current
   project, always keep it up-to-date with any code changes applied.

### Tests

1. If a test suite exists for the current code project, always keep it
   up-to-date with any code changes applied.

2. Before adding tests, read the existing test file to determine its
   scope. Only add tests that are consistent with what is already covered
   there. Do not add tests for a method or behavior simply because you
   changed it - the existing scope determines what belongs.

## Languages

### Emacs Lisp (elisp)

1. All function arguments should be documented in the docstring.

### Python

1. Use the "Google Python Style Guide" for programming style.

2. Respect Ruff rules: Q000

3. Import statements should always be placed at the top of a module, never
   inline in the code.

4. Don't use type annotations in function definitions.

5. Don't document exceptions ("Raises") in function docstrings.
