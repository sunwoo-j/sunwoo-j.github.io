---
title: Do More Options Make a Better Game? Designing Meaningful Choices
date: 2026-10-15 09:00:00 +0900
categories:
- Game Design
tags:
- gdc-notes
- gdc
- game design
- meaningful choice
- level design
description: A level design exercise inspired by Matthias Worch’s GDC 2014 talk. What would make you take a different route the second time around?
reviewed_at: 2026-11-06
lang: en
layout: lily-post
original_url: /posts/meaningful-choice-gdc-2014/
permalink: /en/posts/meaningful-choice-gdc-2014/
comments: true
translation_key: meaningful-choice-gdc-2014
previous:
  url: /en/posts/unity-0/
  title: Unity — 0. A Complete Beginner’s Installation Guide
next:
  url: /en/posts/mechureal-devlog-osm-to-unity/
  title: Bringing OpenStreetMap data into Unity
---

When I hit a fork in a game, I’m usually tempted to try the dead end first. There might be a chest in there. After a few empty rooms, though, I start running straight for the exit. The map still has just as many branches. Somewhere along the way, I stopped caring which one I took.

That habit came to mind while I was reading about Matthias Worch’s GDC 2014 talk, [Decisions That Matter](https://www.worch.com/2014/03/23/decisions-that-matter/). Worch uses DOOM II to explore how players set priorities when several enemies show up at once. I wanted to see how the same idea might work when choosing a route.

## Put the same enemies in a smaller room

Here’s a little encounter I came up with. One enemy attacks from a distance while another runs straight at you. Which gets your attention first?

In a large room, you can keep moving away from the one running at you while you deal with the one across the room. Now squeeze the room into a narrow corridor. Try the same move and you’ll soon have your back to the wall. The enemy right in front of you suddenly feels more pressing.

The **possibility space** of a game covers the actions its rules allow and the outcomes those actions can produce. Changing the room helped me get a feel for that idea. I’ve got the same abilities and the same two enemies, but moving a wall changes what I want to do first.

## Jump across the rooftops or take the alley?

Imagine a platforming level that spans a single city block. You start on a roof, looking across a gap at the exit on the next building. You can also climb down and take the stairs at the end of the alley.

What if a missed jump dropped you right at the foot of the stairs? I’d try the jump every time. Make it and I’m at the exit. Miss it and I’ve still shaved a little distance off the walk.

So let’s move the stairs around the corner and add a ledge below the starting roof. Drop onto the ledge and you can walk straight to the stairs. Miss the rooftop jump and you’ll fall below the ledge, with a long walk around the block ahead of you.

| Route | If you make it | If you slip |
| --- | --- | --- |
| Jump across the gap | Reach the exit immediately | Walk around the block |
| Drop onto the ledge | Walk to the stairs | Climb back up from the alley |

On my first visit I might take the ledge and get a better look at the gap. Once I’ve had a few chances to learn how far I can jump, I might go straight across. This time the level stays the same and my experience changes the decision.

## Can you see where you’ll land?

There’s still a problem if the camera only shows the rooftops. You can’t see the ledge or how far you’ll have to walk if you fall. As far as a first-time player knows, there’s only one route.

I’d pan the camera down a little as the player approaches the edge. I want the ledge, the entrance to the stairs and the alley below to fit in the frame. Even after a failed jump, I can see where I landed and decide what to try next. That’s when **player agency** makes the most sense to me. I can trace where I am now back to a choice I made.

For a playtest, I’d ask the same person to play twice. Then I’d ask what they saw from the edge of the roof on the second run. “I thought I could make it this time” and “Wait, there was another way?” would both show up in my notes as one jump.

## Talk and recording

- Matthias Worch, [Decisions That Matter – Meaningful Choice in Game and Level Design](https://www.worch.com/2014/03/23/decisions-that-matter/)
- [GDC 2014 session overview](https://gdcvault.com/play/1021073/Level-Design-in-a-Day) · [Watch the talk](https://www.youtube.com/watch?v=BEF4GVNzkUw)
