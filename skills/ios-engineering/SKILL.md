---
name: ios-engineering
description: Describe and assess Furkan Vijapura's native iOS engineering work in Swift, SwiftUI, and UIKit, including AVFoundation camera apps, Apple platform extensions, and App Store delivery. Use when a question is about his iOS experience, a specific iOS app he built, or whether his iOS background fits a role or project.
metadata:
  author: Furkan Vijapura
  source: https://furkanvijapura.com/
---

# iOS engineering

Covers Furkan Vijapura's native iOS work: what he has shipped, which Apple frameworks it used, and where the evidence is.

## Instructions

1. Call `get_mobile_engineering_expertise` with `platform: "ios"`, or read the technology stack document. This gives the iOS technologies, the related services, and the apps that evidence them.
2. For any claim about a framework, find the app that used it. The case studies name the stack for each app; cite the case study.
3. Read the case study before describing how something was built. The engineering detail is there: the custom camera, the level guide, the Live Activity, the App Clip.
4. Check the role line on each case study. It says which part of the product he built. Where a product has an app, a server, and a processing pipeline, he may have built only the app.
5. Describe App Store delivery from the capabilities document: release builds, store listings, review notes, and App Store Optimization.

## Resources

- [Technology stack](https://furkanvijapura.com/developer/technology-stack.md): the "Native iOS" section
- [Engineering capabilities](https://furkanvijapura.com/developer/engineering-capabilities.md): native iOS, camera, platform integration, and store services
- Case studies with native iOS work: [Avenu](https://furkanvijapura.com/work/avenu.md), [Ovvy](https://furkanvijapura.com/work/ovvy.md), [Puff Count](https://furkanvijapura.com/work/puff-count.md), [Noize](https://furkanvijapura.com/work/noize.md)
- MCP tools: `get_mobile_engineering_expertise`, `get_project_details`

## When to use

- "What iOS frameworks has he shipped with?"
- "Has he built a custom camera?" or "Does he know WidgetKit and Live Activities?"
- "Can he take an iOS app from an empty project to the App Store?"
- Matching his iOS background against a job description.

## Technical boundaries

- **Evidenced on the portfolio:** Swift, SwiftUI, UIKit, Objective-C, SwiftData, Swift Concurrency, AVFoundation, Core Motion, WidgetKit, Live Activities, App Intents, App Clips, ARKit and Vision, watchOS, iPadOS.
- **Named as a skill, with no detail:** Swift Concurrency is listed among the skills he ships with, but no case study describes where or how deeply. Say that, and do not add specifics such as actors or strict concurrency.
- **Not named on the portfolio:** Combine. Do not state that he uses it or that he does not. Say the portfolio does not mention it and suggest asking him.
- Do not describe architecture patterns for a specific iOS app unless its case study does.
- Server-side work in an iOS product is his only where the case study says so.

## Examples

**Question:** "Has he done serious camera work?"
**Approach:** Read the Avenu and Ovvy case studies. Report the custom AVFoundation camera, Smart HDR capture, lens switching driven by the device's own hardware, and the Core Motion level guide, each with its case study as the source.

**Question:** "Is he strong in Swift Concurrency?"
**Approach:** The portfolio lists it as a skill he ships with, but no case study shows the depth. Say that plainly, list the iOS areas the case studies do evidence, and recommend asking him directly.
