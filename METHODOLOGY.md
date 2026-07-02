# Methodology

A conceptual walkthrough of the pipeline. No code, no data, no weights — by design. Numbers below are approximate and included only where they illustrate an engineering point.

## 1. Corpus preparation

The raw material is exported personal chat history from a messaging app. The cleaning step does several things that matter more than they sound:

- **Role assignment.** In a two-person conversation, one side is the "user" turn and the other (me) is the "assistant" turn the model learns to produce.
- **Correct speaker mapping.** Message stores don't always label the sender the way you'd expect, and the mapping can differ between internal tables. Getting this wrong silently teaches the model the wrong voice, so it's worth verifying against the actual data rather than trusting an export tool's labels.
- **Filtering.** Drop non-text content (images, stickers, forwarded/compressed payloads) that can't become training text.

## 2. PII sanitization

Because the data is private, it's run through lightweight redaction before it's ever used: phone numbers, emails, ID numbers, and card numbers are masked with regular expressions. The rule I followed was to **mask the sensitive span, not drop the whole message** — losing entire messages would distort the conversational rhythm the model is supposed to learn.

## 3. Formatting into training examples

- **Merge adjacent same-speaker messages.** People send several short bubbles in a row. These are merged so turns strictly alternate, which is what a chat template expects.
- **Session segmentation.** A gap of a few hours is treated as a session boundary, so unrelated conversations don't bleed into one training example.
- **Multi-turn chat format.** Examples are built as multi-turn conversations in a standard chat-template (ChatML-style) layout, each carrying a fixed system prompt that fixes the persona.
- **Split.** A conventional train/validation split (roughly 95/5), with de-duplication.

## 4. Training

- **Base model:** a 4B-parameter instruct model, 4-bit quantized, chosen to fit comfortably in 16 GB and load fast.
- **Method:** QLoRA — LoRA adapters on top of the 4-bit base — using an Apple-silicon-native training stack (MLX), not a CUDA/PyTorch pipeline, because the whole point is that it runs on the local laptop.
- **The overfitting lesson.** On a corpus this small, validation loss bottomed out very early (around step 60) and then climbed steadily for the rest of training even as training loss kept falling — textbook overfitting. The right checkpoint is therefore the early one selected by validation loss, **not** the final step. Concretely: keep intermediate checkpoints, watch the validation curve, and pick the minimum. The real cure for the overfitting isn't fewer or more steps — it's a larger, more varied corpus.

## 5. Inference

- **On-demand loading.** The model is not kept resident. It loads when needed (a couple of seconds cold) and is released afterward, so it doesn't tax a machine that's also a daily driver. Generation runs at a usable interactive speed on-device.
- **Template gotchas.** The chosen model family injects empty reasoning tags unless generation explicitly disables that mode; those are stripped so drafts come out clean. Occasional repetition or drift on a small adapter is mitigated the usual way — a mild repetition penalty and a lower temperature — rather than by pretending the small-data model is more robust than it is.

## 6. What I deliberately left out of this document

The specifics of decrypting a local message database, any application-internal file layout, real names or identifiers, message counts tied to a real person, and any of the actual training data or adapters. None of that is necessary to understand the method, and publishing it would defeat the privacy stance the project is built on.
