# Case study: Avenu: The Real Estate Camera

![Avenu: The Real Estate Camera icon](https://furkanvijapura.com/assets/apps/avenu.jpg)

> A native SwiftUI real estate camera for iPhone, with a custom AVFoundation capture stack and automatic AI photo enhancement.

Canonical page: https://furkanvijapura.com/work/avenu · [App Store](https://apps.apple.com/us/app/avenu-the-real-estate-camera/id6803916712)

**Role:** iOS Developer · Built and shipped the iPhone app

## Key constraints

- The people holding the phone are agents and sellers, not photographers, so the camera has to keep every shot level and well exposed on its own
- Property photos are large, high-quality files, and a listing full of them still has to scroll smoothly while saved photos keep full quality
- Enhancement happens on a server after the shoot, so every listing has to reach a clear finish even when the pipeline is slow or a single photo fails
- Every photo has to come back exactly once: bright, complete, and in its place

## Tech stack

Swift, SwiftUI, AVFoundation, Core Motion, ImageIO, Alamofire, Socket.IO

## The write-up

Written in the first person by Furkan Vijapura.

Avenu is an iPhone app that lets real estate agents and property sellers photograph a home, submit a listing, and get back polished, professionally enhanced photos. The product has three parts: the iPhone app, the server behind it, and the automated photo enhancement pipeline. I built the iPhone app, a native SwiftUI app for iOS 18 and later.

### Key Features

**Guided listing creation.** A four-step flow takes someone from property details to photos, review, and submission, so nothing gets missed. Every listing can be edited later, and the same form handles both creating and editing.

**A built-in pro camera.** The camera is custom, built on AVFoundation instead of the stock picker. A live level guide driven by Core Motion keeps every shot straight, with a gentle haptic when the phone snaps to level. Wide and Detail lenses capture whole rooms and the small finishing touches, and the lens options come from the device's own hardware, never from a hard-coded model list.

**Smart HDR capture.** Every shot uses the iPhone's own Smart HDR, balancing bright windows and darker corners in one photo. Pictures come out clean and natural, ready for enhancement.

**Automatic AI enhancement.** Each photo uploads the moment it is taken. Once a listing is submitted, every photo is corrected for lighting, color, and exposure with no editing skills needed, and the app updates live when the enhanced photos are ready.

**Instant before and after.** Touch and hold any enhanced photo to see the original, with a gentle vibration as it switches. It is the quickest way to see the difference.

**Albums ready to share.** One tap saves every photo into its own album for that property, which keeps the camera roll tidy. Individual photos can be shared straight from the app.

### Engineering Challenges & Solutions

#### Dark and missing photos

The iPhone can store several exposures of one scene inside a single photo file. Some of these came back from enhancement too dark, and a few went missing. The system was taught to read these files properly, pick the right exposures, and keep the originals intact. Photos now return bright and complete, and the app previews the correctly exposed frame.

#### Photos showing up twice

Some finished listings showed the same enhanced photo more than once. On a property listing, where first impressions count, a repeated image looks careless. Every upload and every finished photo now carries its own unique tag, and the system checks for repeats at each step, so each photo appears exactly once and in place.

#### Listings stuck on processing

If the editing pipeline was slow, or a single photo failed, a listing could sit on "processing" with no answer and no way forward. An automatic check now finds stalled listings on a regular schedule and gets them moving again, so every listing reaches a clear finish even when something goes wrong.

#### Smooth scrolling at full quality

Property photos are large files. Scrolling through a listing full of them made the app stutter, and in some cases it closed mid-scroll. The app now prepares each photo at exactly the size shown on screen and never downloads the same image twice. Scrolling stays smooth, and saving or sharing still uses the original full-quality file.

#### A camera that got stuck

Leaving the app mid-shoot and coming back could leave the camera on a loading screen, and if another app was using the camera it waited forever. The camera now gets ready before it opens and resumes from one shared session instead of restarting from scratch. When something does block it, a clear retry message replaces the silent wait.

### Results

Avenu launched on the App Store in November 2026. Its listing promises MLS-ready photos in minutes instead of days, with no professional camera equipment needed.
