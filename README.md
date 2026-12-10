# local-llm-self-distillation

English · [简体中文](README.zh-CN.md) · [Deutsch](README.de.md)

Notes on fine-tuning a small language model on a laptop to draft replies in my own writing style, and on why I'd only use it if the other person knows they're talking to a bot.

This repository is a write-up, not a runnable project. There is no code, no data, and no model weights here — the training corpus is private personal messages and stays on the machine it came from. What I can share is the method and the engineering judgment around it.

## The idea

"Self-distillation" here means the teacher and the student are the same person: I fine-tune a small model on my own past replies so it can approximate how I'd respond in a familiar, casual conversation. The goal was narrow: draft a reply in my voice when I can't get to a message quickly. It was never meant to be a general chatbot.

Two constraints shaped everything:

- **On-device only.** The data is private chat history, so it never leaves the local machine. No cloud training, no sending the data through an external LLM to clean it. Everything runs on Apple silicon with 16 GB of unified memory.
- **Transparent disclosure.** If a generated reply is ever actually sent, the recipient is told it's bot-assisted. A model that imitates you well enough to be useful is also good enough to mislead someone; the disclosure is the line I didn't want to cross.

## What's in here

- [METHODOLOGY.md](METHODOLOGY.md) — the pipeline (corpus prep, PII sanitization, formatting, training, inference) described at a conceptual level.

## Limitations

- **Style, not knowledge.** It learns cadence, register, and habits of phrasing. It does not know facts about my life and will confidently make them up.
- **Small data overfits fast.** A few months of one relationship's chat is a tiny corpus. The model started overfitting very early, and the fix is more data, not more steps (see the methodology).
- **Imitation cuts both ways.** The same technique that drafts a friendly reply can impersonate someone. That's exactly why disclosure is non-negotiable and why the data and weights are not published.

## Why write it up at all

Because the interesting part isn't "fine-tune a model" — that's a command. It's the surrounding decisions: keeping private data local, sanitizing it without destroying the signal, noticing overfitting instead of trusting the final checkpoint, and staying clear-eyed about what a style-imitation model should and shouldn't be used for.

## License

MIT — see [LICENSE](LICENSE). These are notes; reuse or adapt them freely.
