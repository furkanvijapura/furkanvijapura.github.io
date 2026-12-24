# Case study: Worldie Draft Futbol

![Worldie Draft Futbol icon](https://furkanvijapura.com/assets/apps/worldie-draft-futbol.jpg)

> A fantasy soccer draft app where friends draft national teams live and follow the tournament together.

Canonical page: https://furkanvijapura.com/work/worldie-draft-futbol · [Google Play](https://play.google.com/store/apps/details?id=com.worldiedraftfutbol)

**Role:** Flutter Developer · Part of the team that built and shipped the app

## Key constraints

- A live draft is only fair if every player sees the same timer, the same turn, and the same picks at the same moment
- One absent player must not stall the draft for the whole league
- Standings have to follow real matches as they happen, including halftime and extra time

## Tech stack

Flutter, Dart, GetX, Dio, Socket.IO, Firebase

## The write-up

Written in the first person by Furkan Vijapura.

Worldie Draft Futbol is a fantasy soccer game built around the 2026 World Cup. Friends form private leagues, draft national teams in a live snake draft, and earn points as the real tournament plays out.

### The Challenge

A draft is a shared, timed event. Every player in a league has to see the same countdown, know whose turn it is, and see each pick the moment it lands, on phones with very different connections. A player who misses their turn cannot be allowed to hold everyone else up, and a late pick cannot be allowed to slip in after the turn has closed. Once the tournament starts, the standings have to follow real matches closely enough that the league table feels live.

### Architecture & Key Decisions

The draft runs on events pushed from the server in real time instead of each phone keeping its own clock, so the timer, the turn order, and the picks stay the same for everyone. When a turn runs out, an available team is assigned automatically and the turn locks, which keeps the draft moving and fair. The snake order, including leagues that are not full, is worked out by the server so every phone shows the same sequence.

After the draft, the same live channel carries match results, so league details and standings refresh as scores change. Push notifications, including match reminders for a player's own teams, open the exact screen they refer to, and league invites open straight in the app through deep links. A banter board gives each league its own chat, alongside a football news feed.

### Results

The app is live on Google Play, with private leagues, live drafts, real-time standings, league chat, and a news feed.
