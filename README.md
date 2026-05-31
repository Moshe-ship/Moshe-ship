# Mousa Abumazin

Arabic-first AI reliability and agent tooling. I build the layer that makes AI agents
trustworthy in the hardest language — then let it generalize.

## 🟦 Mizan — the reliability scale for AI agents

One stack: scan the tool surface, restore and balance the prompt, gate the action,
constrain the arguments, verify the execution, and sign the evidence.

| | repo | does |
|---|---|---|
| spine | **[mizan](https://github.com/Moshe-ship/mizan)** | the stack as one package: preflight, tool gate, MCP scanner, signed OTel receipts |
| scan | [mizan.mcpscan](https://github.com/Moshe-ship/mizan) | multilingual MCP tool-poisoning scanner (BiDi, homoglyph, Arabizi, code-switch) |
| restore / balance | [jabr](https://github.com/Moshe-ship/jabr) · [muqabalah](https://github.com/Moshe-ship/muqabalah) | reversible prompt-context restoration and fail-loud contradiction handling |
| classify | [qadiya](https://github.com/Moshe-ship/qadiya) | constraint-driven case classification + dispatch |
| constrain | [mtg](https://github.com/Moshe-ship/mtg) | Morphological Type Guards for multilingual tool-call arguments |
| verify | [toolproof](https://github.com/Moshe-ship/toolproof) | tool-call verification + signed receipts |
| measure | [arabic-agent-eval](https://github.com/Moshe-ship/arabic-agent-eval) · [case-eval](https://github.com/Moshe-ship/case-eval) | open dialect-split Arabic function-calling benchmark + preflight eval |
| connect | [wasl](https://github.com/Moshe-ship/wasl) | Arabic MCP server (30 tools) |
| operate | [hurmoz](https://github.com/Moshe-ship/hurmoz) · [khwarizmi-hermes-plugin](https://github.com/Moshe-ship/khwarizmi-hermes-plugin) | 63 Arabic skills + reliability preflight for Hermes Agent |
| funnel | [artok](https://github.com/Moshe-ship/artok) | Arabic token-tax calculator across 18 tokenizers |

Honest framing: open, installable, dialect-aware. Scanner is audit/warn-ready, not default-block.

## 🟩 Arabic AI developer toolkit

Small, focused CLIs for building Arabic AI:

- [samt](https://github.com/Moshe-ship/samt) — Arabic audio/TTS quality checker
- [mukhtasar](https://github.com/Moshe-ship/mukhtasar) — offline Arabic summarizer
- [qalam](https://github.com/Moshe-ship/qalam) — Arabic code-doc generator
- [majal](https://github.com/Moshe-ship/majal) — Arabic dataset inspector
- [jadwal](https://github.com/Moshe-ship/jadwal) — Arabic synthetic-data generator
- [khalas](https://github.com/Moshe-ship/khalas) — Arabic prompt optimizer
- [sarih](https://github.com/Moshe-ship/sarih) — Arabic content moderator
- [safha](https://github.com/Moshe-ship/safha) — Arabic web scraper for ML
- [raqeeb](https://github.com/Moshe-ship/raqeeb) — Arabic RTL testing CLI
- [naql](https://github.com/Moshe-ship/naql) — Arabic model-format converter
- [arabench](https://github.com/Moshe-ship/arabench) — Arabic LLM quality benchmark
- [bidi-guard](https://github.com/Moshe-ship/bidi-guard) — invisible BiDi Unicode scanner

## 🟪 macOS & on-device

- [Tarminal](https://github.com/Moshe-ship/Tarminal) — native macOS terminal with real Arabic/RTL shaping
- [Lisan](https://github.com/Moshe-ship/Lisan) — Arabic-first local dictation (Whisper.cpp + Metal)
- [faraid](https://github.com/Moshe-ship/faraid) — Islamic inheritance via al-Khwārizmī's six-case algebra

## About

Digital marketer turned AI product builder. I run an agency on this stack
([Performance MAX](https://performancemaxagency.com)) and build in the open. Models on
[Hugging Face](https://huggingface.co/Mosescreates).
