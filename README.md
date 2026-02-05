# Jira Text Formatting Skill and VS Code Snippets

This repository contains two complementary tools to help you write well‑formatted Jira comments and issue descriptions:

1. **A Claude Code skill** located in `.claude/skills/jira-formatting/SKILL.md`.  The skill teaches Claude how to format text according to Atlassian’s [Text Formatting Notation](https://www.bcgsc.ca/jira/secure/WikiRendererHelpAction.jspa) rules.  When you install this skill in your Claude Code environment, you can ask Claude for help formatting Jira messages or invoke it directly with `/jira-formatting`.  The skill summarises how to add headings, emphasis, lists, links, tables and other constructs using Jira’s wiki renderer syntax.
2. **A VS Code snippet extension** in `vscode-extension/` that provides shortcuts for common Jira formatting patterns.  Once installed, you can quickly insert bold text, headings, tables, code blocks and more using trigger words in markdown files or comments.

## Features

### Jira formatting guidelines

The skill summarises the key formatting options available in Jira’s wiki renderer.  Some of the most important rules include:

- **Headings:** prefix a line with `h1.`, `h2.`, …, `h6.` to create headings of decreasing size【852783925083717†L16-L45】.
- **Text effects:** use `*strong*` for bold text, `_emphasis_` for italic, `??citation??` for citation, `-deleted-` for strikethrough, `+inserted+` for underlined/inserted text, `^superscript^` for superscript, `~subscript~` for subscript and `{{monospaced}}` for monospaced/code text【852783925083717†L47-L83】.
- **Block quotes and colour:** prefix a paragraph with `bq.` to create a block quote or wrap multiple paragraphs in `{quote}`…`{quote}`【852783925083717†L85-L99】.  Use `{color:red}`…`{color}` to change text colour【852783925083717†L105-L109】.
- **Paragraphs and breaks:** a blank line starts a new paragraph.  Use `\\` to force a line break, `----` for a horizontal rule, `---` for a long dash and `--` for a dash【852783925083717†L115-L141】.
- **Links:** `[#anchor]` and `[^attachment.ext]` link to an anchor or attachment, `[http://example.com]` creates a raw external link and `[Text|http://example.com]` adds a named link.  You can also link to email addresses `[mailto:someone@example.com]`, files `[file:///c:/temp/foo.txt]`, define anchors with `{anchor:name}` and link to user profiles `[~username]`【852783925083717†L149-L199】.
- **Lists:** use `*` at the start of a line for bulleted lists and add more `*` for deeper levels; use `-` for alternative bullets.  Numbered lists begin with `#` and deeper levels use additional `#` characters【852783925083717†L201-L243】.  You can mix nested bullet and numbered lists【852783925083717†L240-L283】.
- **Images and attachments:** embed remote or attached images with `!http://host/image.gif!` or `!attached-image.gif!`, create thumbnails with `!image.jpg|thumbnail!` and set attributes such as alignment using `|` and comma‑separated `name=value` pairs【852783925083717†L284-L309】.  Embed movies or other media with `!quicktime.mov|width=300,height=400!` and specify supported formats and properties【852783925083717†L310-L341】.
- **Tables:** create a header row with double pipes and subsequent rows with single pipes, for example `||Heading 1||Heading 2||` followed by `|A1|A2|`【852783925083717†L349-L366】.
- **Advanced macros:** use `{noformat}`…`{noformat}` for preformatted text, `{panel}`…`{panel}` (with optional parameters like `title`, `borderStyle`, `borderColor`, `borderWidth`, `bgColor` and `titleBGColor`) to wrap content in a panel, and `{code}`…`{code}` to create a code block with optional language and panel settings【852783925083717†L368-L441】.
- **Miscellaneous:** escape a special character by preceding it with a backslash (e.g. `\{` to insert `{`) and insert emoticons using text such as `:)`, `:P`, `(y)`, `(flag)` and related variants【852783925083717†L456-L483】.

These rules come directly from the Atlassian Text Formatting Notation documentation【852783925083717†L16-L45】【852783925083717†L368-L441】 and are summarised for convenience.  Consult the documentation for full details.

### VS Code snippet extension

The `vscode-extension/` folder contains a simple snippet extension that can be installed locally.  It registers snippets for the `markdown` language and provides triggers like `jira-bold`, `jira-italic`, `jira-heading2`, `jira-link` and `jira-table`.  When you type a trigger and press `Tab`, the corresponding Jira markup is inserted.  For example, typing `jira-bold` expands to `*your text*`, and `jira-table` creates a table template with headings and two rows.

To use the extension:

1. Install Node.js (v16+ recommended).
2. From the `vscode-extension` directory, run `npm install` (no dependencies, but this step creates a `package-lock.json`).
3. Install the [VS Code Extension Manager](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#installing-the-vsce-cli) if not already installed (`npm install -g @vscode/vsce`).
4. Run `vsce package` inside `vscode-extension` to create a `.vsix` file.
5. In VS Code, press `Ctrl` + `Shift` + `P`, choose **Extensions: Install from VSIX** and select the generated `.vsix` file.

Alternatively, you can copy the snippet file directly into your user snippets by opening **File → Preferences → User Snippets**, selecting **Markdown**, and pasting the contents of `snippets/jira-formatting.json`.

### Installing the Claude skill

To install the `jira-formatting` skill:

1. Locate your personal skills directory (`~/.claude/skills/`).  If it doesn’t exist, create it.
2. Copy the `.claude/skills/jira-formatting` directory from this repository into your skills directory.
3. Restart or reload Claude Code.  The `/jira-formatting` command will then be available, and Claude will automatically apply the skill when you ask how to format Jira messages.

## Contributing

Suggestions and improvements are welcome.  Please follow the Atlassian Text Formatting Notation guidelines when proposing new snippets or examples.

## LLM used

This skill and the accompanying VS Code snippet extension were generated using OpenAI’s ChatGPT. The model summarised Atlassian’s Text Formatting Notation documentation and produced the YAML skill and snippet definitions. The skill can be installed in Claude Code and the snippets can be used in VS Code.
