---
name: summarize
description: Summarize any content (YouTube video, article, whitepaper/PDF, podcast episode, book chapter, etc.) into a rich Inkdrop note with section-by-section breakdowns, linked people/concepts, and companion notes for referenced terms. Use when the user provides a URL, file, or content to summarize into Inkdrop.
user_invocable: true
---

# Summarize

Universal content summarizer for Inkdrop. It takes any input such as a YouTube video, web article, whitepaper/PDF, EPUB book, podcast, lecture, or pasted text and produces a rich Inkdrop note plus supporting reference and person notes.

## Requirements

### Inkdrop access

This skill is designed for **Inkdrop via the official MCP server**. Before first use, the user should configure Inkdrop's local HTTP server and connect the Inkdrop MCP server to Codex. The skill depends on these MCP tools:

- `list-notebooks`
- `search-notes`
- `read-note`
- `create-note`
- `update-note`
- `list-tags`

If the Inkdrop MCP server is not available, stop and tell the user to configure it first. Do not guess at Inkdrop's database layout and do not write directly into Inkdrop's local database.

### Notebook layout

The skill expects an `Investigations` parent notebook in Inkdrop with these sub-notebooks beneath it. Notebook names are defaults and can be adjusted in the Configuration block below.

| Notebook path | Purpose |
|---|---|
| `Investigations/Summaries` | Main summary notes and transcript notes |
| `Investigations/References` | Concept / company / product / place notes |
| `Investigations/People` | Person notes |
| `Investigations/Daily` (optional) | Daily log notes |

Important: Inkdrop MCP can list notebooks and create notes, but notebook creation may need to be done by the user inside Inkdrop first. If the parent notebook or any configured sub-notebook does not exist, ask the user which existing notebook to use or ask them to create the structure.

### CLI tools

Install these before first use, or let Step 0 walk through what is missing:

| Tool | Purpose | Install |
|---|---|---|
| `yt-dlp` | YouTube/podcast download + metadata + subtitles | `brew install yt-dlp` or `pip install yt-dlp` |
| `defuddle` | Web article extraction | `npm install -g defuddle` |
| `pdftotext` | PDF text extraction | `brew install poppler` |
| `pandoc` | EPUB / DOCX to markdown | `brew install pandoc` |
| `mlx_whisper` (optional) | Local audio transcription fallback | `pip install mlx-whisper` |

Alternative to `mlx_whisper`: set `ELEVENLABS_API_KEY` to use ElevenLabs Scribe for transcription.

## Configuration

The skill reads these variables at runtime. Override them via environment variables or edit the defaults here:

```text
INKDROP_ROOT_NOTEBOOK       = Investigations
INKDROP_SUMMARIES_NOTEBOOK  = Summaries
INKDROP_REFERENCES_NOTEBOOK = References
INKDROP_PEOPLE_NOTEBOOK     = People
INKDROP_DAILY_NOTEBOOK      = Daily
```

## Trigger

When the user provides content to summarize: a URL, file path, pasted text, or a request to summarize content already stored in Inkdrop.

## Inputs

- **Source**: URL, file path, Inkdrop note title/ID, or pasted text
- **Audience** (optional): defaults to "general reader"
- **Depth** (optional): defaults to "full"

## Step 0: Bootstrap check

Before doing any work, verify the environment is ready. Skip any check that already passes.

### 0a. Verify Inkdrop MCP availability

Confirm the Inkdrop MCP server is available and that `list-notebooks` works. If not, stop and tell the user they need to configure Inkdrop MCP first.

Then load the notebook list and resolve the configured notebook IDs by path:

- Resolve the parent notebook `Investigations` first.
- Inside that parent, resolve `Summaries`, `References`, and `People`.
- If the parent notebook or any required child notebook is missing, ask the user which existing notebook to use or ask them to create the structure in Inkdrop and rerun.
- If `Investigations/Daily` is missing, continue without daily-note updates.

### 0b. Check required CLI tools

```bash
for tool in yt-dlp defuddle pdftotext pandoc; do
  command -v "$tool" >/dev/null 2>&1 || echo "MISSING: $tool"
done
```

For each missing tool, tell the user what is missing and ask before installing. If the user declines, warn that the corresponding content types will fail.

### 0c. Load person note templates from the skill

The skill ships two plain Markdown templates:

- `templates/new person template.md` — fuller Inkdrop person note
- `templates/new person template (minimal).md` — stripped-down version

Do not copy these into Inkdrop automatically. Use them as source text when creating new person notes.

Once Step 0 passes, proceed to Step 1.

## Step 1: Detect content type and extract text

### YouTube video

```bash
yt-dlp --cookies-from-browser chrome \
  --print "%(id)s|%(title)s|%(duration)s|%(upload_date)s|%(view_count)s|%(channel)s|%(channel_id)s" \
  --no-download "<URL>"

yt-dlp --cookies-from-browser chrome \
  --write-auto-sub --sub-lang en --sub-format json3 \
  --skip-download -o "/tmp/summarize/%(id)s" "<URL>"
```

If auto-subs exist, extract text from the JSON3 file. If not, or if quality is poor, download audio and transcribe it.

### Web article / blog post

```bash
defuddle parse "<URL>" --md -o /tmp/summarize/article.md
```

Extract title, author, date, and domain from defuddle metadata when available.

### PDF

```bash
pdftotext "<path>" /tmp/summarize/paper.txt
```

### EPUB

```bash
pandoc "<path>" -t markdown --wrap=none -o /tmp/summarize/book.md
```

Use headers from the converted Markdown to identify chapter boundaries.

### Other files

For `.docx`:

```bash
pandoc "<path>" -t markdown --wrap=none -o /tmp/summarize/doc.md
```

For plain text: read directly.

### Pasted text / existing Inkdrop note

Read directly from the user message or from Inkdrop via `read-note`.

## Step 1b: Save transcript notes for spoken-word content

For YouTube videos, podcasts, and recorded talks, create a separate transcript note in the `Investigations/Summaries` notebook.

- Title: `<Summary Title> Transcript`
- Tags: `transcript`, plus the content-type tag such as `youtube` or `podcast`
- Body: raw timestamped transcript in Markdown

After creating the transcript note, store its note ID so the main summary can link to it.

## Step 2: Determine Inkdrop output structure

Create summary notes in the `Investigations/Summaries` notebook. Use Inkdrop tags instead of YAML frontmatter.

| Content type | Notebook | Suggested tags | Metadata to include in body |
|---|---|---|---|
| YouTube video | `Investigations/Summaries` | `summary`, `youtube` | source URL, creator, upload date, views, duration, transcript link |
| Article / blog | `Investigations/Summaries` | `summary`, `article` | source URL, creator, published date |
| Whitepaper / PDF | `Investigations/Summaries` | `summary`, `paper` | source path/URL, authors, affiliations, published date |
| EPUB / book | `Investigations/Summaries` | `summary`, `book` | source path, author, published year, ISBN |
| Podcast episode | `Investigations/Summaries` | `summary`, `podcast` | source URL, hosts/guests, duration, transcript link |
| Lecture / talk | `Investigations/Summaries` | `summary`, `lecture` | source, speaker, transcript link |

### Summary note body format

Use standard Markdown only. Do not use Obsidian frontmatter, wikilinks, embeds, callouts, Dataview syntax, or Bases embeds.

```markdown
## TL;DR

[Short overview.]

## Metadata

- Source: <url or file path>
- Creator: <name or Inkdrop note link>
- Published: <date if known>
- Transcript: [<Title> Transcript](inkdrop://note/<id>)   # only when available

## Section 1

[Summary paragraphs]

## Section 2

[...]

## People Mentioned

- [Person Name](inkdrop://note/<id>) — brief context
```

## Step 3: Determine depth and section plan

Summary length must be proportional to the source material.

| Source word count | Target summary words | Sections |
|---|---|---|
| <1,500 | 200-400 | 1-2 |
| 1,500-5,000 | 500-1,200 | 3-5 |
| 5,000-15,000 | 1,500-3,000 | 5-8 |
| 15,000-40,000 | 3,000-6,000 | 8-15 |
| 40,000-80,000 | 5,000-10,000 | 15-25 |
| 80,000+ | 8,000-15,000 | 20-40 |

For long content, summarize section by section. For books, each chapter must get its own substantial section.

## Step 4: Draft the summary note with temporary placeholders

When drafting the summary, use temporary placeholders for linked notes in this exact format:

```text
[[Term]]
```

This is only an internal drafting format. Before finishing, every placeholder must be resolved to a real Inkdrop note link in standard Markdown form:

```markdown
[Term](inkdrop://note/<id>)
```

Use placeholders for:

- people
- places
- companies
- products
- technical concepts
- book / film / show titles

## Step 5: Create or resolve linked notes

This is the most important step. The final note must not contain unresolved `[[...]]` placeholders.

### 5a. Extract placeholders

After drafting the summary body, extract every unique `[[Term]]` placeholder.

### 5b. Resolve existing notes first

For each term:

1. Search Inkdrop for an existing note with that title.
2. If a matching note exists, use its note ID.
3. If no matching note exists, create one in the appropriate notebook:
   - people go in `Investigations/People`
   - concepts / companies / places / products go in `Investigations/References`

### 5c. Create missing reference notes

Create a concise Markdown note in the `Investigations/References` notebook.

Suggested tags:

- `reference`

Suggested body:

```markdown
## Summary

[2-4 sentence explanation.]

## Related

- [Related Term](inkdrop://note/<id>)
```

### 5d. Create missing person notes

Use one of the templates in `summarize/templates/` as the basis for the note body. Prefer the minimal template unless the user asks for richer bios.

Conventions:

- Public figures: write a useful short bio with major roles and why they matter here.
- Private individuals: only include what is known from the source.
- Add an `Updates` section that links back to the content note after the summary note has been created.

### 5e. Replace placeholders with Inkdrop links

Replace every `[[Term]]` occurrence in the draft with:

```markdown
[Term](inkdrop://note/<id>)
```

Then create or update the summary note in Inkdrop with the fully resolved body.

### 5f. Verify

Check that the final note body contains no remaining `[[` sequences.

## Step 6: Update daily note

If the configured `Investigations/Daily` notebook exists, append or create a note titled `YYYY-MM-DD ddd`.

Suggested body section:

```markdown
## Content Summary

- Summarized [Note Title](inkdrop://note/<id>) - [one-line description]
- Created reference notes: [Term 1](inkdrop://note/<id>), [Term 2](inkdrop://note/<id>)
- Created person notes: [Person 1](inkdrop://note/<id>), [Person 2](inkdrop://note/<id>)
```

If the `Investigations/Daily` notebook is not available, skip this step.

## Key rules

1. Use Inkdrop notebooks and tags, not Obsidian folders and frontmatter.
2. Use standard Markdown links with `inkdrop://note/<id>` targets, not Obsidian wikilinks.
3. Do not use Obsidian callouts, embeds, Dataview, Bases, or `.obsidian` vault detection.
4. Every temporary `[[Term]]` placeholder must resolve to a real Inkdrop note before finishing.
5. Keep the summary length proportional to source length.
6. For books, summarize every chapter separately.
7. Use audience-appropriate language.
8. Preserve transcript notes for spoken-word content.
