---
title: "The app I built for all the decisions I never finished"
description: "I start things and leave them. So I built an iPhone app that asks why now, what keeps stopping me, and what would tell me I was wrong."
date: "2026-12-17"
slug: "building-decisions-diary-decision-journal-iphone"
cover: "/images/posts/building-decisions-diary-decision-journal-iphone/decisions-diary-cover.webp"
coverAlt: "An iPhone displaying the Decisions Diary seal screen beside a notebook, pen, and wax seal."
tags:
  - "ios"
  - "swiftui"
  - "ai"
  - "sideprojects"
---

## The back story

There is always one, isn't there? This one starts with my brother.

He was describing a problem his team has. When a new person joins, nobody can tell them why things are the way they are. Why this approach and not that one. Why a tool was picked, why a process exists at all. The answers do exist, but they are spread across people, old threads and tools. And if the people who made the call have moved on, the answers move on with them.

I thought about it for a while, and it felt like my own life story. I am the new person on my own team. I decide to do something, I start, and then it fades. Ask me a year later why I started, what I expected, or what would have told me it was a bad idea, and I will make something up. If it worked, hindsight is 20/20 and I have a nice story about why. If it did not, I call it bad luck. Either way I learn nothing, and I do the same thing again.

That is the loop I wanted to break.

## A habit tracker is not the answer

My first instinct was a habit tracker. Tick a box every day, watch the streak grow. The problem is that a tick tells you that you did something. It does not tell you why you started, what you assumed, or whether the thing is working. Habits are part of decisions and goals. They are not above them.

A habit tracker would have shown me a sad row of empty squares. It would not have told me why the decision died.

## What made me finally build it

I had this idea for a long time and did nothing with it, like so many of my other ideas. Then RevenueCat's Shipaton came along, and unlike last time, I decided to take part in it. I wanted to take part last year as well, but I didn't have an Apple Developer account, so I convinced myself that I did not have enough free time. This time I created the Apple Developer account after starting the project, which tells you that I decided, and not wanted, to build it. To show my commitment, I decided to build this idea itself, because it felt wrong to commit to a decision and then pick something else.

A couple of months before Shipaton, I read two books that further shaped my thinking about decisions.

The first one was *How to Fail at Almost Everything and Still Win Big* by Scott Adams. He says systems beat goals, and his gym example stuck with me. He puts on his exercise clothes and drives to the gym. Some days he walks in, looks around, and leaves. Under his system that still counts as a win, because he showed up. Small thing, but it changes what you are measuring.

The second was Donella Meadows' *Thinking in Systems*. It is about inputs, outputs and feedback, and how the parts connect. If you can see the connections, you get more out of the same system. Put the two together and you get the rule the app is built on: a decision with no actions, no assumptions and no review is a wish.

## What it is

Decisions Diary is an iPhone app for one decision at a time. You bring one choice. You talk it through. The app checks the plan for gaps, you seal it, and you add the actions that will carry it. Later you come back and review it against your own words. It is not a diary that records what you did. It is a tool that keeps asking what you are doing about it. Under the hood it is SwiftUI and Apple's speech recognition, with the AI calls going through a Cloudflare Worker.

## The decisions behind it

### I threw away the first version

Even though I had built it for decisions, the first version leaned towards the habit tracker side. You came in every day, marked things done, and left. The app worked, it just was not the idea I wanted. So I deleted that home screen and rebuilt the app around the decision itself.

### Why now, and what keeps stopping you

Every decision needs two things: a trigger, and the thing that has been winning instead. I had this idea for years. So there was a trigger this year. And something was stopping me all that time, or I would have started earlier.

The app asks for both, and I think of it as a small counseling session. The answers give you better advice, and they tell future you why you did this. They also show you when you are running the same loop again.

### A reality check before you commit

You can tell a long, convincing story about why you are doing something and still not move an inch. So after the talking, the app reads the plan back and looks for the gaps. What do you expect? What are you assuming? What would tell you that you were wrong? It is an editor, not an advisor. It does not pick for you. It asks the questions you skipped.

### Actions, habits and milestones

Making the decision is the easy part. Doing something about it is where most of them die. So every decision can carry actions, and there are two kinds.

Habits are the small, repeated things: a daily check-in, a weekly review, one call a week. Milestones are the bigger, one-time steps: ship the beta, tell ten people, book the course.

Actions are optional. Some decisions need no new habit or milestone, like deciding to stop doing something. But most need at least one, and without them the decision just sits there. The review then has nothing to look at.

This is also where the habit tracker found its place. Habits are still in the app, but inside a decision now, where they have a reason to exist. Together with the milestones, they answer the question I care about: where am I in this decision?

### The coach

I did not want another journal. I wanted something that pushes me towards finishing. That is why the coach is there.

You can fool yourself into thinking you are making progress, and a list of ticks will happily agree with you. The coach reads what you wrote and what you have done since, and says the honest thing, which is sometimes "this is not moving". It only works if you are honest with it, but at least it asks.

### Hold to seal

There is no save button. For a new decision, you press and hold to seal it. I saw a "hold to commit" screen somewhere and it fit. A decision you plan to edit later is not a decision yet. The hold makes it feel like sealing a letter. It is personal, it is yours, and the app will not quietly change it afterwards.

### Talk, do not fill a form

From the start I wanted dictation. A form with twenty fields is a chore, and nobody finishes chores. You speak for two minutes, messy and out of order, and the app builds the structure with you. It is faster too, and the shorter the gap between thinking something and recording it, the better.

## How it went

The first version went live in September. Six updates later, it runs in five languages, and the keywords have changed a few times. What has not happened is marketing. I did not do any. App Store impressions stayed low, mostly because nobody searches for something they do not know exists.

So far it has 12 downloads and one trial that did not convert. So the honest result is a good build with no audience, which taught me the thing I keep relearning.

## What I take from it

Building is easier now than it has ever been. Getting people to know that the thing exists is the hard part, and it matters more than the build. You can make something good, something you want for yourself, and still find that other people do not want it. Or that they would want it and never hear about it.

I still use the app. That was the first goal, and it is met. The second goal, other people using it, is the one still open.

## Links

- [Decisions Diary](https://decisionsdiary.com/)
- [Download Decision Maker: DecisionsDiary on the App Store](https://apps.apple.com/us/app/decision-maker-decisionsdiary/id6811295290) (iPhone, iOS 18 or later)

If you try it, tell me where the check missed a gap or flagged one that was not there.

Until next time!

---

> *Keep adding the bits and soon you'll have a lot of bytes to share with the world.*
