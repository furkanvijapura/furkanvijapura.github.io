# Case study: Noize - Isolate Your Senses

![Noize - Isolate Your Senses icon](https://furkanvijapura.com/assets/apps/noize.jpg)

> A white noise and sleep sounds app for iOS and Android, built from scratch with Live Activities, widgets, Siri, and an App Clip.

Canonical page: https://furkanvijapura.com/work/noize · [App Store](https://apps.apple.com/us/app/noize-isolate-your-senses/id6443955019) · [Google Play](https://play.google.com/store/apps/details?id=com.wve.whiteNoice) · [Website](https://noize.wvelabs.com/)

**Role:** iOS & Flutter Developer · Built from the first commit, on iOS and Android

## Key constraints

- Sound has to keep playing for hours with the phone locked, on both iOS and Android
- The useful controls live outside the app: the Lock Screen, the Dynamic Island, widgets, Siri, and the Action Button
- Trying a shared sound should take one tap, with no full app download first
- No ads and no account, so the app grows through sharing and its store pages

## Tech stack

Flutter, Dart, Riverpod, SwiftUI, WidgetKit, ActivityKit, App Intents, Kotlin, Firebase, AWS CloudFront

## The write-up

Written in the first person by Furkan Vijapura.

Noize is a white noise app for sleep, focus, and calm: sounds across 10 categories, a mixer, and a sleep timer, free with no ads and no account. I built it from the first commit in 2022. That covers the Flutter app, the native Swift and Kotlin pieces around it, the share site, the analytics, and the store listings. The app, its design, and the marketing site were all built with AI-assisted development.

### Key Features

**Sounds and a mixer.** Rain, wind, fan, forest, white noise, and more. Layer up to three sounds, set each one's volume, and save the mix for another night.

**A sleep timer that pauses with you.** Choose from 5 minutes to 2 hours. The timer stops the sound when time is up, and holds its place whenever playback is paused.

**Lock Screen and Dynamic Island.** On iPhone, a Live Activity shows what is playing and how much time is left, on the Lock Screen, in StandBy, and in the Dynamic Island, with a pause button that works without opening the app.

**Siri and the Action Button.** "Play Rain in NOIZE" starts a sound hands-free. The same action can sit on the Action Button or in the Shortcuts app.

**Widgets on both platforms.** Home screen widgets in four sizes on iOS, iPadOS, and Android open a saved mix or any category in one tap. Android also gets a Quick Settings tile, and a long press on the app icon offers the last three sounds.

**Share a sound.** Any sound can be sent as a link or a QR code. On iPhone a friend can press play straight away through an App Clip, with no download.

**Works offline.** Each sound is saved to the device after its first play, so later plays and mixes need no connection.

**Built for everyone.** Screen reader labels on every control, text up to 200%, a Reduce Motion switch, and contrast checks, all enforced by tests. The layout adapts across iPhone and iPad, Split View included.

### Engineering Challenges & Solutions

#### Sound that stopped after 90 seconds on Android

Release builds on Android went quiet after about a minute and a half in the background. The build's resource shrinking was deleting the notification icons that background audio looks up by name. With no media notification to show, Android froze the app. A keep rule now protects those icons, so the notification shows and the sound keeps going.

#### A sleep timer that works while the phone sleeps

A countdown that only ticks while the app is awake drifts as soon as the phone locks. The timer stores the actual time it should end instead of counting down, so it still fires correctly when the phone is locked or the app is suspended. Pausing holds the remaining time, and the Live Activity ring stops draining with it.

#### An App Clip small enough to open from a QR code

An App Clip opened from a link or QR code has to stay under 15 MB, which rules out shipping the Flutter app in it. The clip is written in native SwiftUI and comes to 4.3 MB. It downloads the sound first and then loops it from disk, so play starts in about a second and loops never touch the network.

#### Siri and the Action Button without a second player

The app's audio lives in the Flutter side, which only exists once the app has a window. A second native player for Siri would have fought with it. Instead, a small bridge passes the request to the running app and waits until the Flutter side says it is ready, with no delays or timers. If Noize is already running, the sound starts in place and nothing opens.

#### One link for every phone

A shared sound has to do the right thing wherever it is opened. One web page handles it all. On Android it opens the app, or Google Play if the app is not installed. On iPhone it hands over to the App Clip. On a desktop it shows the sound with both store buttons.

#### Knowing what helps people rest

With no ads and no accounts, the app still needed a way to see what works. Anonymous analytics track one north star: people who listen for 15 minutes or more in a week. No advertising ID is collected, and the tracking can be turned off in Settings.

### Results

Noize has been on the App Store since November 2022 and is live on Google Play. Version 1.2.0, the current release, includes the App Clip, Siri and Action Button support, and the widgets.
