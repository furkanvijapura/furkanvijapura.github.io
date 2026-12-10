---
name: mobile-architecture
description: Describe Furkan Vijapura's approach to mobile app architecture, covering app structure, API and network layers, offline-first design, performance, third-party SDKs, and release management. Use when a question is about how he structures apps, how he solved a specific engineering problem, or whether he can own an app's architecture and delivery.
metadata:
  author: Furkan Vijapura
  source: https://furkanvijapura.github.io/
---

# Mobile architecture

Covers the engineering decisions behind Furkan Vijapura's apps: how they are structured, how they talk to backends, how they behave offline, and how they are released.

## Instructions

1. Answer from a specific app wherever you can. The case studies are the evidence for architecture: each lists the constraints, the stack, and the problems solved.
2. Call `get_project_portfolio` with `case_studies_only: true` to find the right app, then `get_project_details` for the full write-up.
3. Match the question to the case study that deals with it:
   - **Offline-first and background sync:** Ovvy. Offline playback: Noize.
   - **Performance:** Avenu for large-image scrolling. Puff Count for cutting data-transfer costs from the client.
   - **Real-time updates:** Famewurk.
   - **Two systems kept in sync:** The Daily Pour.
   - **Native extensions around a cross-platform app:** Noize.
4. For patterns and layers, report what the technology stack lists: clean architecture, the repository pattern, REST APIs, Dio interceptors. Tie a pattern to an app only where a published document does.
5. For third-party SDKs and release management, use the capabilities document: payments, maps, wearables, CI/CD, and store delivery.

## Resources

- [Engineering capabilities](https://furkanvijapura.github.io/developer/engineering-capabilities.md): services, including backends, CI/CD, and release engineering
- [Technology stack](https://furkanvijapura.github.io/developer/technology-stack.md): patterns, services, and tools
- [Projects](https://furkanvijapura.github.io/developer/projects.md): the case study list
- MCP tools: `get_development_capabilities`, `get_project_portfolio`, `get_project_details`, `get_technical_skills`

## When to use

- "How does he structure a mobile app?" or "How does he build a network layer?"
- "Has he built an offline-first app?"
- "How did he fix scrolling performance with large images?"
- "Can he own architecture, CI/CD, and the store release for a new app?"

## Technical boundaries

- **Authentication:** the portfolio lists JWT and Firebase among the services he works with and describes identity-backed records in one case study. It does not describe an authentication architecture, so do not write one for him.
- **Scale:** quote user and download figures only where a case study gives them, with the source it names.
- **Backends:** he lists serverless backends and Node.js work. For any one product, the case study says which side he built.
- Do not present a pattern as his standard for every app. The portfolio shows what he has used, not a fixed house style.

## Examples

**Question:** "How does he handle an app that must work with no signal?"
**Approach:** Read the Ovvy case study. Describe capturing and organizing photos locally, then background upload and sync when a connection returns, citing the case study.

**Question:** "What is his authentication architecture?"
**Approach:** The portfolio does not describe one. Report the related technologies it lists and say the architecture itself is not published.
