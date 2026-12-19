# Source check · Capital One

**Make each claim in an AI brief traceable.** Research reviewers can inspect source coverage beside time saved. An unsupported claim stops the offline test before anyone relies on the brief.

[Open the interactive concept](https://shalaka003.github.io/capital-one-source-check/) · [One-page proposal](brief.pdf) · [Product reference](https://www.capitalone.com/tech/ai/multicontext-verification-for-agentic-ai-workflows/)

![Interactive preview of Source check](preview.png)

## Try both paths

Start in **Research sandbox · Draft 12**. These examples use simulated records.

| Choose | Expected behavior |
| --- | --- |
| Show gaps | Two unsupported claims remain despite 380 minutes saved. Return both to the author for evidence. |
| Inspect linked draft | The revised draft saves 260 minutes. Continue offline verification with independent reviewers. No lending decisions are made. |

Open **Explore the model** to inspect the underlying scenarios. You can change inputs and replay the decision without affecting a real account.

## Design rationale

Require an accessible source and timestamp for each material fact. A reviewer must be able to locate the original passage. Missing or conflicting evidence returns the case to manual research. This test covers document preparation only and makes no credit decision.

## Pilot and rollback

**Primary measure** · Unsupported claims per audited draft

Pair 80 redacted files by complexity over two weeks. Audit all claims and compare total research plus verification minutes per file. Any unsupported material claim stops expansion. Restore manual summaries, correct the source mapping and replay failures.

## Run locally

Download the repository and open `index.html` in a browser. The preview and `sandbox.html` work without dependencies, accounts, API keys or a build step. Open the proposal from the preview to inspect the experiment design. Reload to reset local state.

## Scope

Independent product exploration by [Shalaka Deshpande](https://github.com/Shalaka003). The examples illustrate a hypothesis. They do not report company performance or imply an affiliation with Capital One. No production connections, transactions or live writes.
