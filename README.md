# Places To Try

**Save food places from anywhere, and turn them into maps you can actually use.**

[Open the app](https://placetotry.com) · [Try the demo map, no account needed](https://placetotry.com/demo)

![Demo map of Milan with saved restaurants shown as pins](images/demo-map.jpg)

This is a product case study. It covers the problem, the decisions behind the app and what comes next. The app is live, and its source code is private.

## Why I built it

I built Places To Try because I was tired of having hundreds of restaurants and places to try scattered across Instagram, TikTok and random notes. I wanted one place that turned all those saves into a map I'd actually use.

## The problem

Restaurant tips arrive everywhere: an Instagram Reel, a TikTok, a friend's Google Maps list, a screenshot, a note on your phone. Each one is saved in a different place, so when you are hungry in a particular neighbourhood, none of them help.

Places To Try is for people who love food and travel, and who save far more places than they ever visit.

## What it does

1. **Capture.** Paste a link from Instagram, TikTok, Google Maps or a web article. You can also upload a screenshot, paste a list of notes, or search by name.
2. **Review.** The app finds the venues in the source and matches them to real places. You confirm, edit or remove them before anything is saved.
3. **Organise.** Group places into maps for a trip, a city or an occasion, and share a map with a public link.
4. **Go.** Open directions, mark a place as "Been there", and build a food passport over time.

It works in English, Italian and Spanish.

![Landing page of Places To Try](images/home.jpg)

## Product decisions

### Launch without the expensive AI features

An AI assistant and an AI itinerary planner were built, then switched off for the free launch. Search over saved places and rules-based itineraries took their place. AI still helps where it matters most, which is reading places out of screenshots and text.

**Trade-off:** a less flashy launch, in exchange for running costs that stay under control before there is any revenue.

### Admit when a link can't be read

Instagram often blocks access to posts, and no official route covers reading any creator's public Reel. When a link can't be read, the app says so and offers a screenshot, a pasted caption or a search instead of guessing.

**Trade-off:** an extra step for the user, in exchange for a map they can trust.

### Treat a place as a location, not a name

Two branches of the same restaurant are two different places, while "Milan" and "Milano" are one city. Matching relies on provider IDs, addresses and distance, and never on the name alone.

**Trade-off:** more work behind the scenes, in exchange for fewer duplicates and wrong pins.

### Share the map, keep the diary private

A shared map shows its places. It leaves out the owner's personal notes and which places they have visited.

### Show the product before asking for an account

The demo opens a real map of Milan, London or New York with no sign-up.

## How it was built

I built Places To Try with [Lovable](https://lovable.dev), an AI app builder. I directed the product, and the AI wrote the code. Larger changes started as a written plan before any code was generated.

| Part | Technology |
| --- | --- |
| Web app | React, TypeScript, Tailwind CSS |
| Maps | MapLibre with OpenFreeMap |
| Data, sign-in and storage | Postgres on Lovable Cloud, with row-level security |
| Venue data | Google Places, with OpenStreetMap as a fallback |
| Reading images and text | Gemini, behind daily usage limits |

Paid services have daily caps, so a spike in traffic can't create an unlimited bill.

## What I would measure

**Main metric:** saved places marked as visited each week. Saving is easy; the product only works if people go.

| Question | Metric |
| --- | --- |
| Do new users reach the value? | Share who save a first place in their first session |
| Does capture work? | Share of pasted links that end in a saved place, by source |
| Do people come back? | Share who save or visit a place again within 30 days |
| Does it spread? | Sign-ups that start from a shared map |

## What's next

- **A phone app**, now in progress, so that saving a place happens where people find it.
- **Evaluations for the AI steps.** Automated tests cover the rules and parsing, but there is no formal scoring yet of how accurately the AI reads places from images and text.
- **More reliable capture** from Instagram, the weakest source today.

---

Built by Pier · [placetotry.com](https://placetotry.com)
