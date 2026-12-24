# Case study: Famewurk: Hip Hop Presents

![Famewurk: Hip Hop Presents icon](https://furkanvijapura.com/assets/apps/famewurk.jpg)

> A battle rap platform for iOS and Android, with an in-app recording studio, millisecond beat sync, and live fan voting.

Canonical page: https://furkanvijapura.com/work/famewurk · [App Store](https://apps.apple.com/us/app/famewurk-hip-hop-presents/id6670555316) · [Google Play](https://play.google.com/store/apps/details?id=com.famewurk.app)

**Role:** Flutter Developer · Built and shipped the iOS and Android apps

## Key constraints

- Phones don't start the camera and the music at the same moment, and even a small gap puts a rapper's words off the beat
- Rappers record in bedrooms, cars, and on the street, but the result still has to sound clean next to a mastered beat
- A shared battle has to look right, and stay scannable, on apps that crop the image
- Recording has to start as fast on the eighth retake as on the first, on every phone
- A rapper who misses a challenge notification misses the battle, so alerts have to arrive every time

## Tech stack

Flutter, Dart, FFmpeg, Firebase, Socket.IO, Node.js, AWS

## The write-up

Written in the first person by Furkan Vijapura.

Famewurk is a battle rap app. A rapper challenges an opponent, both record a video verse, and fans vote for the winner. I built the Flutter app, one codebase for iOS and Android. It talks to a Node.js backend and admin panel hosted on AWS, with Firebase for sign-in and push notifications and Socket.IO for live updates.

### Key Features

**Challenge any rapper.** Pick an opponent, choose a battle style, and send the challenge. They can accept or decline before it expires, and both rappers see where the battle stands at every step.

**Three battle styles.** Rap Battle puts both rappers on the same beat, Verse 4 Verse lets each pick their own, and Acapella is voice and mic alone. New styles can be added from the admin panel without updating the app.

**A built-in recording studio.** Rappers record a video performance over the beat inside the app. Before posting, they set how loud their voice and the beat are, and the app mixes them into one clean video on the phone.

**Fan voting.** Once both rappers have recorded, the battle goes live for everyone on Famewurk to watch and vote. When voting closes, the rapper with the most votes wins.

**Rankings and levels.** Every win counts toward a rapper's level on the leaderboard. The ranking screen shows who is on top and who is climbing.

**Beats from real producers.** Producers on the platform supply the beats. A Producer tab shows each one with links to their social channels.

**The Gym.** A practice mode for warming up. Rappers can record takes on any style and beat without sending a challenge or posting anything.

**Shareable battle cards.** Any battle can become a designed card with a QR code, ready to post on Instagram or send in a chat. Fans scan it and land straight on the battle to vote.

**Live updates.** Votes, accepted challenges, and results appear the moment they happen, with no refreshing. Push notifications tell rappers when someone challenges them or a battle ends.

**Safety and support.** Every rapper agrees to the platform rules before a first battle, and any battle can be reported. A Help & Support page lets people report safety concerns or contact the team directly.

### Engineering Challenges & Solutions

#### Keeping the beat in time with the rapper

Phones don't start the camera and the music at exactly the same moment. Even a small gap made uploaded battles sound off, with words landing slightly before or after the beat. The fix was a custom native beat player that reports exactly when the beat was first heard, alongside the time the camera captured its first frame. When the rapper plays the beat out loud, the app also listens for it in the recording and lines everything up to the millisecond. If the timing can't be trusted, the app asks for a new take instead of posting a bad one.

#### Making phone recordings sound like a studio

Early battles sounded like someone filming a speaker: quiet vocals, a muddy beat, and plenty of background noise. Every take is now mixed with a clean copy of the beat through FFmpeg on the device, and the rapper's voice is brought up to a consistent level automatically. A noise gate quietens the room between lines, and a limiter stops loud moments from distorting. Rappers keep the final say with two simple volume sliders.

#### Battles that look good wherever they are shared

The first share cards had their QR codes cut off on Instagram, which zooms posts to fill the screen and crops the edges. The card was redesigned in a tall format that fits a phone screen, with the QR code kept inside a safe area that never gets cropped. It still scans easily with a profile picture on top.

#### Smooth recording on every phone

Two phone-specific problems showed up in testing. On some iPhones the picture trailed the sound. On some Android phones each re-record started a little later than the last, so after a few retakes rappers were losing the first seconds of their verse. Both were fixed at the source. On iPhone the sound now follows the picture's timing, and on Android the cause was how the camera was being shut down between takes. Retakes now start as quickly the eighth time as the first.

#### Notifications that always arrive

On Android, notifications that arrived while the app was open never appeared, so rappers missed new challenges and battle results unless the app was closed. The published build was removing the notification icon to save space. Keeping it fixed the problem, and alerts now appear every time.

### Results

Famewurk is live on the App Store and Google Play, with its App Store release in November 2026. It is free, with no in-app purchases and no ads.

The project's published case study reports 12,400+ battles within 24 hours, 99.8% crash-free sessions, and a 4.3x increase in rappers.
