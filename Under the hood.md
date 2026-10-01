# Under the hood

How the library turns a prompt for a tiny answer into a probability distribution over your options and a confidence, and what every one of the returned numbers is.

## System 1

### The trick: one token as the readout

An LLM always computes a probability distribution over every possible token before it answers. That process is there whether you actually need a sentence down the line or not; normal chat completions requests ask for the sampled output and the API carries the distribution around anyway. The trick is to request the distribution itself:

1. The model is asked a single question and reads the logprobs of the answer's first (and only) generated token. The generated token itself is irrelevant and gets discarded. What matters is the letter and digit logits making up the probability distribution over your options.
2. The distribution over your options is exactly this kind of readout: the probability of the answer token being each of the letters or digits that stand for every option.

That single generated token is the entire decision: no deliberation, no chain of thought, no structured output parse (those are System 2's job.

### The request

Every System 1 question goes out as a plain non streaming POST to `{apiBaseUrl}/chat/completions`, carrying the prompt plus a set of settings tuned to make the single generated token the answer itself:

- `max_tokens: 1` (the answer is a single token, one single pass of the model)
- `temperature: 0` (greedy: always the most likely symbol)
- `logprobs: true, top_logprobs: 20` (the report window of candidates for that one token)
- thinking and reasoning disabled (`chat_template_kwargs: { enable_thinking: false }`), so the one token isn't wasted on a think tag

The `top_logprobs` number is deliberately portable rather than generous: 20 is the window that OpenAI and OpenRouter cap at, vLLM's server default `--max-logprobs` is also 20, and llama.cpp accepts up to 50. At 20 the request is safe everywhere logprobs exist, and realistic option counts still fit: symbols that fall outside the window simply contribute 0 to their option's probability.

The prompt itself changes per question type only in the list and the closing ask. For `choice()`, each option is rendered as `A: key — description`, and the prompt closes with "Answer with exactly one letter (A, B, C). Reply with that single letter and nothing else."

### Turning the logprob window into a distribution

The window that comes back is not options: it is the top tokens for one generation, which often include half spellings, spaces, punctuation. Each question type defines how a raw token folds into a candidate symbol:

1. `choice()` folds any case or spacing variant of a letter onto the bare uppercase letter: " B", "b" and "B." are all the same candidate.
2. `score()` takes an exact single digit and rejects everything else, so "10" or "1." or "three" cannot blur a neighboring level's probability.
3. `noul()` takes the first alphabetic run of the token, lowercased, and matches the words y, yes, yeah and yep on the yes side, and n, no, nope and nah on the no side. Anything else contributes nothing.

From there the readout is shared: for every symbol the best variant probability survives, all others contribute 0, and the symbol probabilities are normalized so the distribution sums to 1.

The winning option that comes back in `answer.choice` is whichever letter (folded, normalized) held the highest probability; what lands in your code is your own option name, never the letter.

### Confidence

`confidence` (present on `choice()` and `score()`) is the shannon entropy of the normalized distribution, divided by the entropy of the uniform one, complemented against 1:

`H = -Σ p·ln(p) / ln(n)`, and `confidence = 1 - H`.

Read as a decision maker: an even spread across the options is maximum entropy, the model has no clear instinct, and the confidence nears or hits 0; a single peak sends it towards 1. A concrete trio worth having in your head, with two options: half and half is 0, all on one side is 1, 0.9 against 0.1 is about 0.56.

There is no confidence on `noul()`: with only two outcomes, the single yes/no probability describes the whole judgment, and a value near 0.5 already is the "no clear read" signal in itself.

### No signal

When no candidate symbol at all shows up in the top logprobs window, the distribution falls back to uniform rather than empty: an all zero distribution would fake a mysterious "100 percent not this" answer, whereas a uniform one is useless in a visible, correct way. Concretely:

- On `score()`: every level ties, the score lands on the exact spectrum midpoint and the confidence reads 0.
- On `noul()`: the value lands on exactly 0.5, the visible neutral for a binary judgment.
- On `choice()`: every option ties, the argmax falls on the first entry and the confidence reads 0, so a confidence threshold in your code catches the case.

The companion rule on the transport side: a response that carries no logprobs at all is an error, not a fallback. There is no signal to read, and a made up uniform answer would silently lie.

## System 2

> **Work in progress.**
> Not yet implemented, but will just use an LLM with structured outputs and the choice to reason or not.

It will live behind the same `mode` option: `mode: 'system2'` is already accepted by the types and currently throws "Not implemented yet", so a `choice()`/`score()`/`noul()` program can adopt it later without reshaping anything.
