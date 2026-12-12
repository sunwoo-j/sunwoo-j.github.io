---
title: Discord Bot DIY — 0. Concepts and a Development Plan
date: 2024-05-21 10:45:40 +0900
last_modified_at: 2024-06-25 18:01:58 +0900
categories:
- Python
- discord.py
tags:
- python
- discord
- bot
- planning
description: What Discord bots do and how I plan to build one.
reviewed_at: 2026-11-06
lang: en
layout: lily-post
original_url: /posts/discord-bot-0/
permalink: /en/posts/discord-bot-0/
comments: true
translation_key: discord-bot-0
next:
  url: /en/posts/discord-bot-1/
  title: Discord Bot DIY — 1. Creating a Discord Bot
---
> In this entry
> - What is a Discord bot?
> - Planning the bot

## Getting started

At some point, [Discord](https://discord.com/) became part of everyday life for me and the people around me. It is a place to talk with friends and people who share our interests. Plenty of other platforms offer text and voice chat, though. What keeps me using Discord is its **extensibility**, and **bots** are a big part of that.

## What is a Discord bot?

If you have joined a reasonably large Discord server, you have probably seen unusual members with a bot badge. These are programs that respond to **events** and **commands**. They can moderate a server, play music in a voice channel, and handle many other tasks.

<img src="/assets/img/discord bot/0_0.png" alt="What is a Discord bot? — illustration" style="display: block; margin-left: auto; margin-right: auto; width: 60%;">

*Bots connected to a League of Legends Discord server.*

I run a small server and have tried [quite a few bots](https://top.gg/). Sometimes I had to cobble several of them together to get one feature working. Other times I couldn’t find a bot that did what I had in mind.

> If it does not exist, make it.

That is why I decided to build a small Discord bot of my own.

## Planning the project

There are several ways to work with the Discord API, using languages and runtimes such as Python, Java, JavaScript with Node.js, and C#. Python is the language I know best, so that is what I will use.

> To use the API, register an **application** and create a bot.
{: .prompt-info}

> Automating a regular user account as a self-bot is [prohibited by Discord](https://support.discord.com/hc/en-us/articles/115002192352-Automated-User-Accounts-Self-Bots). Use a bot account and bot token.
{: .prompt-warning}

I’d like to put the things I’ve wanted for our server into one bot and give everyone a few more reasons to hang out together.

| Category | Example features |
| --- | --- |
| Member management | Warnings, bans, user registration and deletion |
| Entertainment | Virtual wagering, minigames, simulated investing |
| Utilities | Music, text-to-speech, web search |

I want people to be able to use virtual currency in minigames and a mock stock market. That means keeping track of who owns what, so I’ll start with member management. Music playback and web searches can wait until I feel like adding them.

I could probably piece together enough code from around the web to get a bot running. I’d like to take this opportunity to learn how to use the Discord API myself.

## Development environment

For readers following along, this was the environment recorded in May 2024:

> - Windows 11, 64-bit
> - Python 3.12.3
> - `pip` 24.0
> - `discord.py` 2.x. The original entry incorrectly listed 3.7.4; the exact patch version used at the time could not be verified.
> - Visual Studio Code 1.89.1
