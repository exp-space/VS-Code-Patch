# VS-Code-Patch
**Run at you own risk**, or actually **don't**. GPT made. Tested by narrow usage only, mainly via working with large notebooks and some python files.

## Some Features not mentioned below
Multi-line find tool, always visible "edit cell" on hover toolbar, some cell drag/drop changes and maybe the most important: I can actually use VS code with large notebooks now. See code for some comments, by GPT. Everything to follow is GPT from now on:

I've accumulated an extensive AI-generated patch for VS Code 1.148.0, primarily addressing notebook performance, UI defects, kernel lifecycle issues and redundant background operations. Most of the implementation has not been manually reviewed. This is not a release, a recommendation to execute it, or a contribution proposal. Some of the individually documented modifications may nevertheless be useful to people working on the codebase. Take whatever is useful and discard the rest.

# VS Code 1.148.0 patch

Defaults below are active with the full patch. Add only overrides to `settings.json`; merge existing objects rather than duplicating keys. The patch also installs the customized Markdown math grammars and palette on Windows and the matching WSL server.

## Find / Replace

| Setting | Default | Effect |
|---|---|---|
| `editor.find.defaultWidth` | `838` | Preferred outer width in CSS pixels, for both text editors and notebooks. Range `419`–`4096`; clamped to available space. Manual resizing remains available. |
| `editor.find.trimTrailingNewlineOnPaste` | `true` | Remove one terminal newline after a nonblank line when pasting into Find or Replace. Preserve intentional blank lines. |
| `notebook.find.keepMarkdownEditing` | `true` | Prefer Markdown source when enabled in Find filters; leave matched cells editing after Find closes. |
| `notebook.cellToolbarAvoidFind` | `true` | Move overlapping cell toolbars below Find/Replace. |

Width changes apply on the next opening of Find; a manual width is retained until its configured default changes.

## Notebook opening

| Setting | Default | Effect |
|---|---|---|
| `notebook.opening.foldLevels` | `[]` | Restore saved folds if empty; otherwise fold the specified heading levels (`1`–`6`), replacing saved folds. |
| `notebook.opening.collapseCellInputs` | `null` | `true`: collapse inputs; `false`: expand; `null`: restore saved state. Independent of output collapse. |
| `notebook.opening.collapseCellOutputs` | `null` | `true`: collapse code cell outputs; `false`: expand; `null`: restore saved state. Independent of input collapse. |
| `notebook.opening.invertCellInputCollapseFor` | `[]` | Invert explicit collapse preference for listed language IDs, e.g. `["markdown", "plaintext"]`. Ignored when preference is `null`. |

Active opening policies apply before viewport rendering and reset the initial scroll position to the top. Output collapse applies to code cells only; it does not change or clear output data.

## Notebook statistics

| Setting | Default | Effect |
|---|---|---|
| `notebook.metrics.showHover` | `true` | Middle hover statistics, including aggregate totals and Shift-to-characters. |
| `notebook.metrics.showMarkdownRenderTime` | `true` | Last completed Markdown rendering duration in expanded source footer. Excluded from code execution totals. |

Colours are native entries under `workbench.colorCustomizations`:

| Colour ID | Default | Effect |
|---|---|---|
| `notebook.markdownMetrics.foreground` | `#A6E22E` | Markdown source counts in hover/footer. |
| `notebook.codeMetrics.foreground` | `#FFFFFF` | Code source counts in hover/footer. |

## Markdown highlighting

| Setting / scope | Default | Effect |
|---|---|---|
| `markdown.annotations.enabled` | `true` | Recognize `TODO` and `NOTE` in Markdown source. Reload window after changing. Does not disable math highlighting. |
| `keyword.other.annotation.markdown` | `#F92672` | Annotation foreground, set using a native `editor.tokenColorCustomizations.textMateRules` entry. |
| `[markdown]` → `editor.semanticHighlighting.enabled` | `false` | Use TextMate colouring instead of semantic highlighting. |
| `[markdown]` → `editor.bracketPairColorization.enabled` | `true` | Colour matching bracket pairs. |
| `[markdown]` → `editor.maxTokenizationLineLength` | `100000` | Extend tokenization to long Markdown/LaTeX source lines. |

The full LaTeX palette is registered natively. Override individual scopes using TextMate rules; the palette below is copied verbatim from the supplied settings.

## Modified native settings

| Setting | Default | Effect |
|---|---|---|
| `notebook.cellToolbarLocation` | `{"default": "right"}` | Accepts `left`, `25%`, `75%`, `right`, `hidden` per notebook type; old `center` maps to `right`. |
| `extensions.autoUpdate` | `"off"` | Disable automatic extension updates by default; explicit user and policy settings retained. |

## Full example — current defaults

```jsonc
{
    // FIND / REPLACE
    "editor.find.defaultWidth": 838,                           // Preferred outer width in pixels (419–4096)
    "editor.find.trimTrailingNewlineOnPaste": true,            // Trim one terminal newline after nonblank text
    "notebook.find.keepMarkdownEditing": true,                 // Leave matched Markdown cells editing
    "notebook.cellToolbarAvoidFind": true,                     // Avoid overlap with Find

    // NOTEBOOK OPENING STATE
    "notebook.opening.foldLevels": [],                         // [] restores saved folds; [1, 2] folds those levels
    "notebook.opening.collapseCellInputs": null,               // true: collapse; false: expand; null: restore
    "notebook.opening.collapseCellOutputs": null,              // true: collapse; false: expand; null: restore
    "notebook.opening.invertCellInputCollapseFor": [],          // Language IDs inverting collapse preference

    // NOTEBOOK STATISTICS
    "notebook.metrics.showHover": true,                        // Middle hover statistics; Shift changes count type
    "notebook.metrics.showMarkdownRenderTime": true,           // Last render time; excluded from totals
    "workbench.colorCustomizations": {
        "notebook.markdownMetrics.foreground": "#A6E22E",      // Markdown count colour
        "notebook.codeMetrics.foreground": "#FFFFFF"           // Code count colour
    },

    // MODIFIED NATIVE SETTINGS
    "notebook.cellToolbarLocation": {
        "default": "right"                                    // left, 25%, 75%, right, hidden
    },
    "extensions.autoUpdate": "off",                            // Disable automatic extension updates

    // MARKDOWN SOURCE HIGHLIGHTING
    "markdown.annotations.enabled": true,                      // TODO/NOTE recognition; reload after change
    "[markdown]": {
        "editor.semanticHighlighting.enabled": false,          // Use TextMate highlighting
        "editor.bracketPairColorization.enabled": true,        // Colour bracket pairs
        "editor.maxTokenizationLineLength": 100000             // Tokenize long LaTeX source lines
    },

    // MARKDOWN / LATEX PALETTE (verbatim from supplied settings)
    "editor.tokenColorCustomizations": {
        "textMateRules": [
            {"scope": "comment.line.math.tex",                     "settings": {"foreground": "#75715E", "fontStyle": ""}}, // Comments: % ...
            {"scope": "line.separator.math.tex",                   "settings": {"foreground": "#FD971F", "fontStyle": ""}}, // Row breaks: \\
            {"scope": "punctuation.math.delimiter.tex",            "settings": {"foreground": "#F8F8F2", "fontStyle": ""}}, // Delimiters: [], |, \left, \right, \langle
            {"scope": "keyword.control.spacing.math.tex",          "settings": {"foreground": "#AE81FF", "fontStyle": ""}}, // Spacing: \quad, \qquad, \,, \!, \hspace
            {"scope": "constant.character.escape.math.tex",        "settings": {"foreground": "#E6DB74", "fontStyle": ""}}, // Escaped characters: \%, \&, \$, \#
            {"scope": "meta.environment.math.tex",                 "settings": {"foreground": "#A6E22E", "fontStyle": ""}}, // Nested environment declarations
            {"scope": "constant.character.greek.math.tex",         "settings": {"foreground": "#66D9EF", "fontStyle": ""}}, // Greek letters: \alpha, \lambda, \Omega
            {"scope": "entity.name.function.math.tex",             "settings": {"foreground": "#A6E22E", "fontStyle": ""}}, // Structural commands: \frac, \sqrt, \binom, \boxed
            {"scope": "entity.name.function.accent.math.tex",      "settings": {"foreground": "#A6E22E", "fontStyle": ""}}, // Accents: \hat, \bar, \vec, \widetilde
            {"scope": "entity.name.function.font.math.tex",        "settings": {"foreground": "#A6E22E", "fontStyle": ""}}, // Fonts and text: \mathbb, \mathscr, \mathbf, \text
            {"scope": "entity.name.function.operator.math.tex",    "settings": {"foreground": "#A6E22E", "fontStyle": ""}}, // Named operators: \log, \dim, \ker, \Hom
            {"scope": "keyword.operator.large.math.tex",           "settings": {"foreground": "#FD971F", "fontStyle": ""}}, // Large operators: \sum, \prod, \int, \bigoplus
            {"scope": "keyword.operator.relation.math.tex",        "settings": {"foreground": "#F92672", "fontStyle": ""}}, // Relations: =, <, >, \equiv, \subseteq, \neq
            {"scope": "punctuation.math.operator.latex",           "settings": {"foreground": "#F92672", "fontStyle": ""}}, // Binary operators: +, -, *, /, \otimes, \times
            {"scope": "keyword.operator.arrow.math.tex",           "settings": {"foreground": "#66D9EF", "fontStyle": ""}}, // Arrows: \to, \mapsto, \Rightarrow
            {"scope": "constant.other.symbol.math.tex",            "settings": {"foreground": "#66D9EF", "fontStyle": ""}}, // Special symbols: \infty, \partial, \nabla, \emptyset
            {"scope": "keyword.control.math.tex",                  "settings": {"foreground": "#AE81FF", "fontStyle": ""}}, // Formatting controls: \limits, \displaystyle, \notag
            {"scope": "keyword.control.macro.math.tex",            "settings": {"foreground": "#AE81FF", "fontStyle": ""}}, // Macro definitions: \newcommand, \def, \renewcommand
            {"scope": "constant.character.math.tex",               "settings": {"foreground": "#66D9EF", "fontStyle": ""}}, // Unclassified LaTeX commands and custom macros
            {"scope": "punctuation.separator.alignment.math.tex",  "settings": {"foreground": "#EA7C0E", "fontStyle": ""}}, // Alignment separator: &
            {"scope": "punctuation.separator.math.tex.colon",      "settings": {"foreground": "#EA7C0E", "fontStyle": ""}}, // :
            {"scope": "punctuation.math.script.tex",               "settings": {"foreground": "#F92672", "fontStyle": ""}}, // Subscript and superscript operators: _ ^
            {"scope": "punctuation.math.begin.bracket.curly",      "settings": {"foreground": "#F8F8F2", "fontStyle": ""}}, // Opening curly brace: {
            {"scope": "punctuation.math.end.bracket.curly",        "settings": {"foreground": "#F8F8F2", "fontStyle": ""}}, // Closing curly brace: }
            {"scope": "punctuation.math.begin.bracket.round",      "settings": {"foreground": "#F8F8F2", "fontStyle": ""}}, // Opening parenthesis: (
            {"scope": "punctuation.math.end.bracket.round",        "settings": {"foreground": "#F8F8F2", "fontStyle": ""}}, // Closing parenthesis: )
            {"scope": "punctuation.separator.math.tex",            "settings": {"foreground": "#F8F8F2", "fontStyle": ""}}, // Punctuation: , : ; !
            {"scope": "punctuation.math.prime.tex",                "settings": {"foreground": "#FD971F", "fontStyle": ""}}, // Primes: ' ''
            {"scope": "variable.parameter.macro.math.tex",         "settings": {"foreground": "#FD971F", "fontStyle": ""}}, // Macro arguments: #1, #2, ..., #9
            {"scope": "constant.numeric.math.tex",                 "settings": {"foreground": "#dadad5", "fontStyle": ""}}, // Integers and decimal numbers
            {"scope": "keyword.control.environment.math.tex",      "settings": {"foreground": "#A6E22E", "fontStyle": ""}}, // Nested environment commands: \begin, \end
            {"scope": "entity.name.type.environment.math.tex",     "settings": {"foreground": "#E6DB74", "fontStyle": ""}}, // Nested environment names: aligned, matrix, cases
            {"scope": "punctuation.definition.math.begin.markdown","settings": {"foreground": "#8197B4", "fontStyle": ""}}, // Opening math delimiters: $, $$, \begin{align*}
            {"scope": "punctuation.definition.math.end.markdown",  "settings": {"foreground": "#8197B4", "fontStyle": ""}}, // Closing math delimiters: $, $$, \end{align*}
            // INDIVIDUAL
            {"scope": "entity.name.function.math.tex.frac",        "settings": {"foreground": "#A6E22E", "fontStyle": ""}}, // \frac
            {"scope": "entity.name.function.math.tex.boxed",       "settings": {"foreground": "#A6E22E", "fontStyle": ""}}, // \boxed
            {"scope": "punctuation.math.delimiter.tex.rangle",     "settings": {"foreground": "#AE81FF", "fontStyle": ""}}, // rangle
            {"scope": "punctuation.math.delimiter.tex.langle",     "settings": {"foreground": "#AE81FF", "fontStyle": ""}}, // langle
            {"scope": "meta.symbol.punctuation.math.tex.period",   "settings": {"foreground": "#F92672", "fontStyle": ""}}, // .
            {"scope": "punctuation.separator.math.tex.comma",      "settings": {"foreground": "#F92672", "fontStyle": ""}}, // ,
            {"scope": "punctuation.math.delimiter.tex.left",       "settings": {"foreground": "#AE81FF", "fontStyle": ""}}, // \left
            {"scope": "punctuation.math.delimiter.tex.right",      "settings": {"foreground": "#AE81FF", "fontStyle": ""}}, // \right
            {"scope": "keyword.other.annotation.markdown",         "settings": {"foreground": "#F92672", "fontStyle": ""}}, // TODO, NOTE
        ]
    },
}
```

`--no-extras` omits optional features and the Markdown grammar/palette integration; `--no-cell-metrics` omits the native hover implementation. `notebook.find.keepMarkdownEditing` and the first-cell clear scroll correction remain active without extras.

## Source collection

`python3 vscode_1148_patch_final_22.py --collect-sources` creates the same read-only compressed source archive as the former standalone collector. Use `--collect-sources --help` for the collection options; `--include-settings` remains opt-in.
