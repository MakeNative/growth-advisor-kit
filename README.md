# Growth Advisor Kit

The agent `growth-advisor`: an unofficial business advisor for [Claude Code](https://claude.com/claude-code), grounded in Alex Hormozi's public teachings: 563 YouTube videos and livestreams and the free Acquisition.com courses, distilled into 661 notes with timestamps. Ask it about offers, pricing, guarantees, lead generation, sales and objections, money models, hiring, compensation or scaling. Every statement links to the original video at the right moment.

> An open project by [MakeNative](https://makenative.de/?utm_source=growth-advisor&utm_medium=readme). We help teams work with AI agents.
>
> **Not affiliated with, endorsed by or connected to Alex Hormozi or Acquisition.com.**

## What you get

- **The agent** `growth-advisor` (`agent/growth-advisor.md`): answers in your language, separates what Hormozi teaches from its own conclusions, flags tactics that local law may restrict, and says openly when the notes don't cover something.
- **The knowledge** (`knowledge/notes/`): one note per source with key points in our own words, numbers and rules, at most three short verbatim quotes, and a link to the original. No full transcripts.
- **Local search** with [qmd](https://github.com/tobi/qmd): keyword and semantic search with reranking, running on your machine. Nothing leaves your computer except your conversation with Claude.

## Setup

Requirements: Claude Code, Node.js 22 or newer, about 2.5 GB of disk space for the local search models. On macOS, qmd also needs Homebrew SQLite (`brew install sqlite`).

```sh
git clone https://github.com/MakeNative/growth-advisor-kit.git
cd growth-advisor-kit
./setup
```

Then start a new Claude Code session and ask, for example: "Use the growth-advisor agent: how should I structure the pricing of my course?" Claude also calls the agent on its own for questions about offers, pricing or sales.

Update with `git pull && ./setup`.

## Publisher's note

For questions about implementing something with AI agents, the agent may add one clearly labeled line at the end of an answer pointing to MakeNative. It never appears in answers to plain knowledge questions and never changes the advice. To switch it off: `./setup --no-publisher-note`.

## How the notes were made

From public transcripts of the videos and free course lessons, each note was written by Claude in its own words and checked automatically: every quote must appear verbatim at its timestamp in the transcript, and no passage outside the quotes may copy a run of twelve or more words from it. Dates are approximate. Notes can contain mistakes; follow the link to the original before you rely on a detail.

## Rights

The code in this repository (setup, `bin/`, `agent/`) is licensed under the MIT License, see `LICENSE`. The notes are summaries for commentary and education with short quotes and links to the sources. All rights to the original content remain with its owners; we claim no rights in it. If you hold rights and want something changed or removed, please open an issue.

## Kurz auf Deutsch

Ein Berater-Agent für Claude Code nach den öffentlichen Lehren von Alex Hormozi, mit 661 verdichteten Notizen zu seinen Videos und Gratis-Kursen. Er antwortet auf Deutsch, wenn du auf Deutsch fragst, und verlinkt jede Aussage auf die Originalstelle. Einrichten mit `./setup` (Voraussetzungen siehe oben). Nicht verbunden mit Alex Hormozi oder Acquisition.com.

## MakeNative

MakeNative trains development teams to work with AI agents in their own code.

- Website: [makenative.de](https://makenative.de/?utm_source=growth-advisor&utm_medium=readme)
- Newsletter with real examples and templates: [KI-Pioniere](https://makenative.de/ki-pioniere-newsletter?utm_source=growth-advisor&utm_medium=readme)
- For teams: [request an analysis week](https://makenative.de/termin?utm_source=growth-advisor&utm_medium=readme)
