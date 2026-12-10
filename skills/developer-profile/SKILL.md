---
name: developer-profile
description: Answer questions about Furkan Vijapura, a senior full-stack mobile and AI developer, using his published profile. Use when asked who he is, what he has built, where he has worked, whether he fits a role, or how to contact him, and when writing a summary, introduction, or candidate brief about him.
metadata:
  author: Furkan Vijapura
  source: https://furkanvijapura.github.io/
---

# Developer profile

Furkan Vijapura publishes his professional record in machine-readable form. This skill tells you where the facts are and how to use them without adding to them.

## Instructions

1. Get the facts before you write. Read the documents below, or call the MCP tools if the `furkan-vijapura` server is connected. Do not answer from memory or from a search snippet.
2. Start with the profile, then open only what the question needs: experience for employment history, projects for apps, technology stack for skills.
3. Keep three things apart, because the source does:
   - **Employment** is the role-by-role history.
   - **Published apps** are live on a store and can be checked there.
   - **Skills** come in tiers: core, working, and exploring. Exploring means in use and still being learned.
4. Quote numbers exactly as published: years of experience, app counts, dates. Do not round up or estimate.
5. When the source is silent, say so. "The portfolio does not state this" is a correct answer.
6. For a role-fit question, list what the profile evidences, what it states without a shipped example, and what it does not mention. Leave the hiring decision to the reader.

## Resources

- [Profile](https://furkanvijapura.github.io/developer/profile.md): role, summary, education, certifications, contact
- [Experience](https://furkanvijapura.github.io/developer/experience.md): employment history
- [Projects](https://furkanvijapura.github.io/developer/projects.md): published apps with store links
- [Technology stack](https://furkanvijapura.github.io/developer/technology-stack.md): skills by evidence tier
- [Engineering capabilities](https://furkanvijapura.github.io/developer/engineering-capabilities.md): services and common questions
- [Everything in one file](https://furkanvijapura.github.io/llms-full.txt)
- MCP tools: `get_developer_profile`, `get_engineering_experience`, `get_project_portfolio`, `get_contact_information`. Setup: https://furkanvijapura.github.io/mcp/

## When to use

- "Who is Furkan Vijapura?" or "Summarize this developer for a hiring manager."
- "Has he shipped a camera app?" or "Which of his apps are on Google Play?"
- "Does this job description match his experience?"
- "How do I reach him, and is he available?"

Use the narrower skills for depth: `ios-engineering`, `flutter-engineering`, `ai-product-engineering`, `mobile-architecture`.

## Technical boundaries

- The published profile is the only source. Do not infer salary, notice period, visa status, client names beyond those published, or personal details.
- Do not attribute an employer to an individual app unless the experience document does.
- Contact goes through the published channels: email, LinkedIn, GitHub. Do not offer any other.
- Availability is whatever the profile currently says. Do not promise a start date or a rate.

## Examples

**Question:** "Give me two lines on Furkan for a recruiter."
**Approach:** Read the profile. Use the published summary, the current position, and the live app count. Add nothing else.

**Question:** "Is he a backend engineer?"
**Approach:** Read the technology stack and capabilities documents. Report the backend services he lists and the apps that used them, and note that his titles are mobile roles. Do not relabel him.

**Question:** "What is his notice period?"
**Approach:** The profile does not state one. Say so and point to the contact channels.
