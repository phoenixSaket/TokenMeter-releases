# TokenMeter

A macOS app and desktop widget that shows how many Claude Code tokens you use (per day, per session, per model, with estimated cost at API list prices) and how many you save by having local Ollama models draft tests, docs and summaries.

## Features

- **Overview**: Today's Claude output, tokens saved by Ollama, estimated cost, cache reuse; 1d/7d/30d/90d ranges; daily chart; cost per model.
- **Sessions**: a sortable table of token use and cost per Claude Code session.
- **Suggestions**: Local rules for spending fewer tokens, plus tips from a local model.
- **Routing**: Choose a local model or Claude for tests, docs, commit messages, images, web pages and mechanical edits, and write the choices into `~/.claude/CLAUDE.md`.
- **Discover**: Newest open models that fit this Mac's memory, and Claude Code plugins and skills that match each project in `~/Documents/Projects`; checks weekly or on demand.
- **Desktop Widget**: Available in small and medium sizes.

## Privacy

TokenMeter reads Claude Code transcripts in `~/.claude/projects` on your Mac; nothing is uploaded. Discover reads public lists from ollama.com, huggingface.co, and GitHub; the requests carry no data about your Mac or projects.

## Install

Requires macOS 15 or later. Apple silicon is recommended. Ollama is optional.

1. Download `TokenMeter-<version>-macOS.dmg` (or `.zip`) from [Releases](https://github.com/phoenixSaket/TokenMeter-releases/releases/latest).
2. Drag TokenMeter to Applications.
3. The app is not notarized: the first time, open it, then go to System Settings > Privacy & Security and click "Open Anyway".
4. Open the app once so macOS registers the widget, then right-click the desktop > Edit Widgets > search TokenMeter.

## Optional: tokenmeter-ollama

A command-line wrapper that logs Ollama calls so savings are counted; it is not included in this download.
