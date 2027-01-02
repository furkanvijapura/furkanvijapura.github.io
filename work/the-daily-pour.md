# Case study: The Daily Pour

![The Daily Pour icon](https://furkanvijapura.com/assets/apps/the-daily-pour.jpg)

> An AI-powered spirits review app for iOS and Android that identifies bottles by barcode and label.

Canonical page: https://furkanvijapura.com/work/the-daily-pour · [App Store](https://apps.apple.com/us/app/the-daily-pour/id6502606142) · [Google Play](https://play.google.com/store/apps/details?id=com.bottleraiders)

**Role:** iOS & Flutter Developer · Built and shipped the app

## Key constraints

- Inconsistent physical products: many bottles lacked clear labels or had mismatched shapes, making automated identification unreliable
- Two systems of record: a WordPress backend and a Node.js/MongoDB backend had to stay in sync, including in real time
- Guest access: browsing needed to work without forcing signup, without opening a security gap

## Tech stack

Flutter, Vue.js, Node.js, MongoDB, AWS, Figma

## The write-up

Written in the first person by Furkan Vijapura.

The Daily Pour (formerly Bottle Raiders) is an AI-powered spirits review app that scans bottle labels and barcodes to surface aggregated ratings from expert and user reviews.

### The Challenge

Two separate challenges shaped the build. Real bottles are messy: labels are often worn, missing, or oddly shaped, which made naive image matching unreliable on its own. The second challenge was structural. The product ran on two backends at once, a WordPress system and a Node.js/MongoDB system, and both had to agree on the same data quickly.

### Architecture & Key Decisions

WordPress writes get pushed through a REST API to Node.js, which checks MongoDB and applies whatever updates are needed. One system stays the source of truth for a given change, so the two databases don't end up racing each other.

For scanning, barcode recognition works alongside label-based AI matching. If a barcode alone isn't enough to identify a bottle, the label picks up the slack.

Guest browsing needed to work without a signup wall, but writing a review or building a watchlist needed a real account. So anyone can browse and scan; only signed-in users can save.

### Results

The app shipped on the App Store and Google Play. Forbes covered it, describing the ambition as building "the Vivino for premium spirits" — a specific, checkable line, not a generic compliment.
