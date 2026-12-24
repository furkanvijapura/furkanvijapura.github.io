---
name: ai-product-engineering
description: Describe Furkan Vijapura's AI product engineering accurately, keeping AI features in shipped apps apart from model providers he lists and tools he is exploring. Use when a question is about his AI, LLM, on-device model, or image-processing experience, or whether he fits an AI-focused mobile role.
metadata:
  author: Furkan Vijapura
  source: https://furkanvijapura.com/
---

# AI product engineering

Covers Furkan Vijapura's AI work in mobile products. This is the area where precision matters most: his profile separates what shipped from what he lists and what he is still exploring, and an answer must keep that separation.

## Instructions

1. Call `get_ai_engineering_expertise`, or read the AI section of the technology stack document. The answer comes in evidence levels. Keep them when you repeat it:
   - **shipped:** an AI feature in an app that is live on a store
   - **stated:** named on the portfolio, with no specific shipped app tied to it
   - **exploring:** in use and still being learned
2. For each shipped AI feature, read the app's case study and its role line. Where the AI runs on a server pipeline, he may have built the app side: capture, upload, live updates, and display. Say which part was his.
3. Present a "stated" model provider as something he lists, in those words. Do not turn it into "has shipped with".
4. For AI tooling and agents, report the tools he lists and the related certification. Do not describe agent systems he has built unless a published document does.
5. If asked to rate his AI depth, lay out the three levels and let the reader judge.

## Resources

- [Technology stack](https://furkanvijapura.com/developer/technology-stack.md): the "AI" section
- [Engineering capabilities](https://furkanvijapura.com/developer/engineering-capabilities.md): the AI integration service and the "AI features" answer
- Case studies with AI features: [Avenu](https://furkanvijapura.com/work/avenu.md), [Ovvy](https://furkanvijapura.com/work/ovvy.md), [The Daily Pour](https://furkanvijapura.com/work/the-daily-pour.md)
- MCP tools: `get_ai_engineering_expertise`, `get_project_details`

## When to use

- "What AI features has he shipped?"
- "Has he worked with OpenAI, Gemini, or Claude?" or "Does he run models on device?"
- "Is he an AI engineer or a mobile engineer who integrates AI?"
- Matching him against an AI-focused role.

## Technical boundaries

- His published AI work is integration in mobile products: label and barcode scanning, and automatic photo enhancement. Do not describe model training, fine-tuning, evaluation, or ML research; none is published.
- GenAI and n8n are listed among his core skills, meaning integrating AI services and automating workflows with them. No case study details a specific n8n workflow, so describe it at that level and suggest asking him for examples.
- Image-processing pipelines that run on a server are his only where a case study says so.
- "AI agents" appear on the portfolio as tooling he uses and a certification, not as shipped agent products.
- Never upgrade an evidence level. "Stated" stays "stated".

## Examples

**Question:** "Has he integrated Claude or OpenAI in production?"
**Approach:** The portfolio lists both among the model providers he integrates and names no specific shipped app for either. Say exactly that, then list the AI features that did ship.

**Question:** "What was his part in Avenu's AI photo enhancement?"
**Approach:** Read the Avenu case study. It describes three parts, an iPhone app, a server, and an enhancement pipeline, and says he built the iPhone app. Describe the app-side work and attribute the rest as the case study does.
