---
name: flutter-engineering
description: Describe and assess Furkan Vijapura's Flutter and Dart work for iOS and Android, including state management, native Swift and Kotlin integration, and cross-platform architecture. Use when a question is about his Flutter experience, a Flutter app he built, or how he combines Flutter with native code.
metadata:
  author: Furkan Vijapura
  source: https://furkanvijapura.github.io/
---

# Flutter engineering

Covers Furkan Vijapura's cross-platform work: the Flutter apps he has shipped to both stores and the native code he writes around them.

## Instructions

1. Call `get_mobile_engineering_expertise` with `platform: "flutter"`, or read the technology stack document, for the Flutter technologies and the apps that evidence them.
2. Use `platform: "android"` as well when the question is about the Android side. His Android work on the portfolio is native integration around Flutter apps, in Kotlin.
3. For "how does he handle native features from Flutter", read the Noize and Famewurk case studies. They describe native Swift and Kotlin pieces working alongside the Flutter app.
4. Name the state management he lists, and only that. Tie each to an app where a case study names it.
5. Use the published app list to say which Flutter apps are live on both stores. Do not guess from a store link how an app was built: only a case study stack or the capabilities document says an app is Flutter.

## Resources

- [Technology stack](https://furkanvijapura.github.io/developer/technology-stack.md): the "Flutter for iOS and Android" and "Native Android integration" sections
- [Engineering capabilities](https://furkanvijapura.github.io/developer/engineering-capabilities.md): the Flutter service and the "native iOS apps, Flutter apps, or both" answer
- Case studies with Flutter work: [Famewurk](https://furkanvijapura.github.io/work/famewurk.md), [Noize](https://furkanvijapura.github.io/work/noize.md), [The Daily Pour](https://furkanvijapura.github.io/work/the-daily-pour.md), [The NotME App](https://furkanvijapura.github.io/work/the-notme-app.md)
- MCP tools: `get_mobile_engineering_expertise`, `get_project_details`, `get_project_portfolio`

## When to use

- "Which of his apps are Flutter?" or "Has he shipped Flutter to both stores?"
- "What state management does he use?"
- "Can he write the native side when Flutter is not enough?"
- Choosing between native and Flutter for a project he might build.

## Technical boundaries

- **Evidenced on the portfolio:** Flutter, Dart, Riverpod, GetX, Dio and Dio interceptors, clean architecture, the repository pattern, FFmpeg on device, and native Swift and Kotlin targets alongside a Flutter app.
- **Android scope:** Kotlin widgets, a Quick Settings tile, app shortcuts, and App Links around Flutter apps. The portfolio does not present a fully native Android app, so do not call him a native Android app developer.
- Do not name a state management library, a Flutter version, or a package he has not listed.
- Platform channels: describe the native bridges the case studies describe. Do not add implementation detail they do not give.

## Examples

**Question:** "Has he solved a hard Flutter problem?"
**Approach:** Read the Famewurk case study. Summarize the beat-sync problem between camera and music, the native beat player, and the on-device FFmpeg mix, with the case study as the source.

**Question:** "Can he build a native Android app in Kotlin?"
**Approach:** Report the Kotlin work the portfolio shows, which is native integration around Flutter apps. Say that a fully native Android app is not evidenced.
