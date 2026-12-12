---
title: The Psychology of UI/UX — 0. Why Interfaces Need to Understand People
date: 2026-02-16 18:40:00 +0900
last_modified_at: 2026-02-16 18:40:00 +0900
categories:
- UI/UX
tags:
- ux
- ui
- interaction
- design
description: What’s the difference between UI and UX? Consider what it takes to use a healing potion in a game.
reviewed_at: 2026-11-06
lang: en
layout: lily-post
original_url: /posts/ui-ux-0/
permalink: /en/posts/ui-ux-0/
comments: true
translation_key: ui-ux-0
previous:
  url: /en/posts/discord-bot-7/
  title: Discord Bot DIY — 7. Building a SQLite Database
next:
  url: /en/posts/unity-0/
  title: Unity — 0. A Complete Beginner’s Installation Guide
---
> In this entry
> - What UI and UX mean
> - Why interface design deserves attention
> - Topics for this series

## What are UI and UX?

You’re down to your last few hit points. You open your inventory, switch to the consumables tab, find the red bottle, and double-click. Too late. Your character is dead, with twenty healing potions still in the bag.

The inventory menu, the tabs, and the potion icon are all part of the **user interface (UI)**. The interface is how you give a system instructions and get feedback. Voice commands and controller vibrations count, too.

The **user experience (UX)** covers everything you go through when you use that system. How hard was it to find the potion? Did you manage to drink it in time? How unfair did that death feel? Even with the same inventory layout, the answers can depend on how quickly the menu opens and whether it pauses the game.

| Question | UI (User Interface) | UX (User Experience) |
| --- | --- | --- |
| What are we looking at? | Menus, icons, hotkeys, sound effects | Everything from noticing low health to finding and drinking a potion |
| What might we ask? | Where should the potion icon go? | Why do players die with potions left in their bags? |
| What could go wrong? | The potion count is too small to read. | Players start fights without realizing they’re out of potions. |
| What could we change? | Make the number larger. | Warn players before a fight if they’re low on potions. |

## Why think about UI/UX separately?

Suppose opening your inventory pauses the game. Even if you’re carrying dozens of consumables, you have plenty of time to find a potion. Still, going through the same menus every time you’re low on health gets old.

What if the fight keeps going? Now you have to keep an eye on the enemy while you look for the potion. Good luck doing that if the inventory window opens right over them.

Letting players assign a potion to a hotkey saves them a trip through the inventory. That raises a couple more questions. Where should we show how many potions are left? How will players know that pressing the key worked?

That’s a lot to consider for a single potion. What I’m most curious about is **where players are looking in the middle of a fight and how much else they can pay attention to**.

## What this series will cover

I’d like to take questions like these one at a time, see what psychology can tell us, and try out those ideas in interface design.

- How familiarity affects usability
- The relationship between target size and distance
- Choice complexity and decision time
- Memory limits and information placement
- Response time and immersion
- How complexity shifts between the system and the user
- Aesthetics and perceived usability

## References

- Nielsen Norman Group, [The Definition of User Experience (UX)](https://www.nngroup.com/articles/definition-user-experience/) — a discussion of the scope of user experience.
- Nielsen Norman Group, [10 Usability Heuristics for User Interface Design](https://www.nngroup.com/articles/ten-usability-heuristics/) — basic principles for evaluating an interface.
