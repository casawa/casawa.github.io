---
title: Tear Down Your Scaffolding
date_label: Summer 2025
series: Operating in change
part: 1
summary: Build what you need today, and plan to delete it
---
<p class="note-top">These are mindsets I’ve learned operating in a time of rapid change, with companies going through paradigm shifts. Removing scaffolding is an idea that’s widely out there now; it’s still here as I wrote this in 2025, when it was a little less popular, and this first post sets the foundation for the rest of the series.</p>

In 2023, the best AI products were held together by scaffolding, because the models weren’t good enough and we had to build around them. That was the right call at the time, but leaving it up as the models got better would have been a mistake.

Take RAG, where the best setups used to search and then make one LLM call to generate the answer, as the models weren’t good enough to do agentic looping. It would be a mistake to just wait for them to get better; it’s best at these times to release something and use whatever scaffolding it takes to get a product out there (with some minimum bar). However, what’s also a mistake is *not revisiting when things change*, such as retrying agentic looping and then removing that scaffolding.

**At the bottom of the curve, you may need scaffolding. As the curve progresses, it’s a mistake not to revisit that scaffolding and throw it away.**

## Change comes in S-curves

<figure class="figure">
<svg viewBox="0 0 420 260" role="img" aria-label="An S-curve of capability over time: slow at first, then a rapid rise, then a plateau.">
<path d="M40 16 V220 H404" fill="none" stroke="#111" stroke-width="1.5"/>
<path d="M48 208 C200 208 180 40 396 36" fill="none" stroke="#b81f0a" stroke-width="3" stroke-linecap="round"/>
<text x="222" y="248" text-anchor="middle">Time</text>
<text transform="translate(22 118) rotate(-90)" text-anchor="middle">Capability</text>
</svg>
</figure>

A new technology often starts as a toy, until it reaches an inflection point where it rapidly delivers value, and then it matures, and LLMs are a great example of this. The first S-curve was scaling up pretraining, which led from GPT-1 to GPT-3.5, which powered the first ChatGPT, and then to GPT-4 and beyond.

Even though GPT-3.5 had many issues (hallucinations!) and GPT-4 was already trained, OpenAI still launched ChatGPT with GPT-3.5, winning market share[^1] and user feedback and data, and then quickly delivered more value with further models, so getting something imperfect out there beat waiting.

## The same goes for your tools

You might have tried an AI tool and found it wasn’t useful. Try to make it work for you, and even if you can’t, come back later, because it has probably changed.

And it wasn’t necessarily a mistake to build things in-house when the outside options were young and you needed to ship. **It is a mistake not to replace them once the outside part is changing much faster than yours.**

## Make deleting part of the job

Put “delete obsolete scaffolding” on your roadmap, in every function, as a first-class task, whether that’s your tech stack or even your partners.

That goes for how you work, too:

- **Keep your skills fluid.** Re-test AI tools every few months. Yesterday’s “toy” becomes tomorrow’s advantage.
- **Shrink your boundaries.** Let go of past self-definitions (“I don’t use AI tools”) to stay ahead of faster adopters.

What you built to get here was right at the time, but that doesn’t mean it’s right to keep it.

[^1]: I don’t have 100% certainty on this, but the story I’ve heard is that OpenAI feared Anthropic was going to release a chatbot, and hence tried to swoop in before them. It’s possible in an alternative universe, without this decision, that Anthropic would dominate the consumer market :). Related [article](https://www.nytimes.com/2023/02/03/technology/chatgpt-openai-artificial-intelligence.html).
