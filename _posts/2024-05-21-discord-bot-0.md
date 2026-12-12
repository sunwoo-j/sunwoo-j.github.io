---
title: 디스코드 봇 DIY - 0. 개념과 개발 계획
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
description: 디스코드 봇의 개념과 봇 개발 계획
reviewed_at: 2026-11-06
lang: ko
english_title: Discord Bot DIY — 0. Concepts and a Development Plan
english_description: What Discord bots do and how I plan to build one.
translation_url: /en/posts/discord-bot-0/
---
> 이 글에서 다루는 내용
> - 디스코드 봇이란 무엇인가
> - 디스코드 봇 개발 계획

## 들어가며

어느샌가 친구들과 얘기할 때는 으레 [**디스코드(Discord)**](https://discord.com/)부터 켜게 됐다. 채팅이나 음성 통화야 다른 곳에서도 할 수 있는데, 굳이 디스코드를 고집하는 이유가 뭘까? 내 경우엔 **봇(Bot)**을 붙여서 서버에 필요한 기능을 마음대로 추가할 수 있다는 점이 크다.

## 디스코드 봇이란?

디스코드를 이용하면서 어느 정도 규모가 있는 서버에 들어가 봤다면 파란 딱지가 붙어있는 수상하게 생긴 녀석들을 보았을 것이다. 이 녀석들이 바로 봇인데, **이벤트**나 **명령어**에 자동으로 응답하여 임무를 수행하는 코드 덩어리들이다. 인간 운영자를 대신해 서버를 관리하기도 하고 음성 채널 안에서 음악을 재생하기도 하는 등 정말 다양한 사용처가 있다.

<img src="/assets/img/discord bot/0_0.png" alt="디스코드 봇이란? — 화면 예시" style="display: block; margin-left: auto; margin-right: auto; width: 60%;">
*디스코드 LoL 서버에 접속해 있는 봇들*

나도 작은 서버를 운영하면서 필요할 때마다 [봇을 찾아](https://top.gg/) 추가해 봤다. 그런데 기능 하나를 쓰려고 봇을 몇 개씩 섞어 써야 할 때도 있고, 아무리 찾아도 딱 내가 원하던 기능은 없을 때도 있었다.

<center><blockquote><i>"안 되면 되게 하라"</i></blockquote></center>

그래서 직접 나만의 작은 디스코드 봇을 만들기로 결심했다.

## 개발 계획 세우기

디스코드 API를 다루는 방법에는 여러 가지가 있다. Python, Java, JavaScript(Node.js), C# 등 다양한 언어와 실행 환경을 활용할 수 있다. 어차피 나도 Python이 제일 익숙하기 때문에 개발은 Python으로 진행하기로 했다.

> 디스코드 API를 활용하기 위해서는 **애플리케이션(Application)**을 등록하고 봇을 생성해야 한다.
{: .prompt-info}
> 일반 사용자 계정을 자동화하는 self-bot은 [Discord에서 금지](https://support.discord.com/hc/en-us/articles/115002192352-Automated-User-Accounts-Self-Bots)한다. 봇 계정과 봇 토큰을 사용하자.
{: .prompt-warning}

일단 우리 서버에서 쓰고 싶었던 기능을 한 봇에 모아 보려고 한다. 사람들이 같이 놀 거리도 좀 늘어났으면 좋겠다.

| 분류         | 포함되는 기능들 (예시)          |
| :----------- | :------------------------------ |
| 사용자 관리  | 경고와 밴, 유저 등록/삭제       |
| 엔터테인먼트 | 도박 시스템, 미니게임, 모의투자 |
| 유틸리티     | 음악 재생, TTS, 웹 검색         |

미니게임이나 모의투자에 가상 화폐를 쓰려면 우선 누가 얼마를 갖고 있는지 기록할 수 있어야 한다. 그래서 사용자 관리부터 만들기로 했다. 음악 재생이나 웹 검색은 다른 기능과 별로 얽힐 일이 없으니 생각날 때 하나씩 추가해도 되겠다.

당장 돌아가게만 할 거면 여기저기서 코드를 가져다 짜깁기해도 되겠지만, 이참에 디스코드 API를 제대로 써 보고 싶다.

## 개발 환경

혹시나 따라 해 볼 분들을 위해 당시 개발 환경도 적어 둔다.

> 2024년 5월 기준
> - 윈도우 11 (64비트)
> - Python 3.12.3
> - `pip` 24.0
> - `discord.py` 2.x (원문에 적힌 3.7.4는 오기이며, 당시 사용한 정확한 패치 버전은 확인하지 못했다.)
> - Visual Studio Code 1.89.1