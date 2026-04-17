# agsousa-ai-skills

Personal AI skills for Codex, starting with an Inkdrop-native summarization workflow.

This repository was inspired by [reysu/ai-life-skills](https://github.com/reysu/ai-life-skills). The core idea is the same: keep reusable life/admin workflows in versioned skill folders. This repo adapts that approach from the original Claude Code + Obsidian setup to Codex + Inkdrop via MCP.

## Skills

- [`summarize/`](./summarize) - summarize a YouTube video, article, PDF, EPUB, podcast, or pasted text into Inkdrop, plus linked reference and person notes

More skills may be added later, but the repo is intentionally small right now.

## Install

Codex loads local skills from `$CODEX_HOME/skills/` which is usually `~/.codex/skills/`.

```bash
git clone https://github.com/A13X9/agsousa-ai-skills.git ~/src/agsousa-ai-skills
mkdir -p ~/.codex/skills
ln -s ~/src/agsousa-ai-skills/summarize ~/.codex/skills/summarize
```

If you use a non-default Codex home directory, symlink into `$CODEX_HOME/skills/` instead.

## Usage

Ask Codex to use the `summarize` skill on a URL, a local file, pasted text, or an Inkdrop note.

Examples:

```text
Use the summarize skill on https://youtube.com/watch?v=...
Use the summarize skill on /path/to/paper.pdf
Use the summarize skill on "The Singularity Is Near.epub"
```

The skill writes its output into Inkdrop instead of an Obsidian vault:

- summary notes go to `Investigations/Summaries`
- concept / company / product / place notes go to `Investigations/References`
- person notes go to `Investigations/People`
- daily rollups optionally go to `Investigations/Daily`

## Inkdrop Setup

Create this notebook structure in Inkdrop before first use:

```text
Investigations
  Summaries
  References
  People
  Daily        # optional
```

The skill expects the official Inkdrop MCP server to be configured in Codex. Inkdrop MCP reference:

- https://docs.inkdrop.app/reference/mcp-server

The current skill also assumes these common tags exist or can be created as needed:

- `summary`
- `reference`
- `transcript`
- content-type tags such as `youtube`, `article`, `paper`, `book`, `podcast`, `lecture`

## Requirements

The `summarize` skill relies on local extraction tools:

- `yt-dlp` for YouTube and podcast metadata/subtitles
- `defuddle` for article extraction
- `pdftotext` for PDFs
- `pandoc` for EPUB and DOCX conversion
- `mlx_whisper` optionally for local transcription fallback

If spoken-word transcription should use ElevenLabs Scribe instead, set `ELEVENLABS_API_KEY`.

## MemPalace

This repo includes a `mempalace.yaml` so the project can be mined cleanly into `summarize` and `general` rooms.

Use the official MemPalace docs here:

- https://mempalaceofficial.com/guide/getting-started.html

Typical setup for this repo:

```bash
mempalace init . --yes
mempalace mine .
```

Generated local artifacts such as `.mempalace/` and `entities.json` are ignored.

## License

MIT. See [LICENSE](./LICENSE).
