---
title: 디스코드 봇 DIY - 2. 기본적인 명령어 설정
date: 2024-05-24 11:07:32 +0900
last_modified_at: 2024-06-27 13:34:40 +0900
categories:
- Python
- discord.py
tags:
- python
- discord
- bot
description: discord.py 확장 라이브러리로 명령어 설정하기
reviewed_at: 2026-11-06
lang: ko
english_title: Discord Bot DIY — 2. Basic Commands
english_description: Create commands, convert parameters, and handle errors with discord.py.
translation_url: /en/posts/discord-bot-2/
---
> 이 글에서 다루는 내용
> - `Client`에서 `Bot`으로 전환하기
> - `Command`를 활용해 명령어 생성하기
> - 간단한 error handling 설정하기

## Bot과 확장 라이브러리

지난 글에서는 `on_message()`에서 메시지가 `$hello`로 시작하는지 확인했다. 명령어가 늘 때마다 이런 조건문을 하나씩 추가하려면 꽤나 번거롭겠다. 이번에는 `Client`를 상속한 [`Bot`](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html?#bot)을 써서 명령어를 등록해 보자.

### 1. Bot으로 명령어 추가하기

```python
from discord.ext import commands

import discord

intents = discord.Intents.default()
intents.message_content = True
bot = commands.Bot(command_prefix='!', intents=intents) # 명령어 인식 기호
```

`discord`와 별도로 `discord.ext`에서 `commands`를 불러온다. `Bot`을 만들 때 지정하는 `command_prefix`는 명령어 앞에 붙일 문자열이다. 여기서는 `!`로 정했으니 `hello`라는 명령어를 등록하면 `!hello`로 호출할 수 있다.

> `command_prefix`에 `('!', '?')`처럼 접두사를 여러 개 지정해도 된다. 빈 문자열을 넣으면 접두사 없이 명령어 이름만으로 호출할 수 있다.
{: .prompt-info}

비동기 함수에 `@bot.command` 데코레이터를 붙이면 명령어로 등록된다. 지난 글의 코드와 비교하기 쉽도록 아래 예제에서는 접두사를 다시 `$`로 바꿨다.

```python
# bot.py 
# 수정 전
import os, discord
from dotenv import load_dotenv

load_dotenv()
TOKEN = os.getenv('BOT_TOKEN')

intents = discord.Intents.all()

client = discord.Client(intents=intents)

@client.event
async def on_ready():
    print(f'{client.user}(으)로 접속했습니다.')

@client.event
async def on_message(message):
    if message.author == client.user:
        return

    if message.content.startswith('$hello'):
        await message.channel.send('Hello!')

client.run(TOKEN)
```

```python
# bot.py 
# 수정 후
import os, discord
from discord.ext import commands
from dotenv import load_dotenv

load_dotenv()
TOKEN = os.getenv('BOT_TOKEN')

intents = discord.Intents.all()

bot = commands.Bot(command_prefix='$', intents=intents)

@bot.event
async def on_ready():
    print(f'{bot.user}(으)로 접속했습니다.')

@bot.command(name='hello')
async def hello(ctx):
    await ctx.send('Hello!')

bot.run(TOKEN)
```

두 경우 모두 `$hello`라고 입력하면 봇이 답한다. 두 번째 코드에서는 `name='hello'`로 명령어 이름을 지정해 뒀으니 `on_message()`에서 메시지 내용을 일일이 검사할 필요가 없다.

> **`ctx`**는 명령어를 실행한 사람이 누군지와 어떤 채널에서 입력됐는지 등의 [**Context 정보**](https://discordpy.readthedocs.io/en/latest/ext/commands/commands.html#invocation-context)를 담고 있다.
{: .prompt-info}

![수정 후 — 화면 예시](/assets/img/discord%20bot/2_1.png)

`Command`를 쓰면 또 좋은 점이 내가 쓴 함수 중 명령어에 해당하는 것이 무엇인지 인지하고 있으며, 따로 추가하지 않아도 `help` 명령어로 봇에 설정된 명령어들의 목록을 보는 것이 가능하다는 점이다.

```python
@bot.command(name='hello', help="인사를 합니다")
```

![수정 후 — 화면 예시](/assets/img/discord%20bot/2_2.png)

명령어 decorator에 `help` argument를 추가하면 설명도 달 수 있다. 어떤 명령어들이 있고 무엇을 하는지 사용자에게 보여줄 수 있는 가장 간단한 방법이다. 이런 식으로 `Client`에는 없는 추가 기능들이 `Bot`에 자잘하게 있다.

### 2. 명령어에 Parameter 추가하기

`Client`로 명령을 받을 때는 전부 string으로 받기 때문에 함수 안에서 type 변환을 해야 했지만, `Command`를 활용하면 parameter에서 **원하는 type**을 미리 설정할 수 있다. 아래는 간단한 예시다.

```python
@bot.command(name='곱하기', help="숫자 두 개를 곱합니다")
async def multiply(ctx, first_int: int, second_int: int):
    product = first_int * second_int
    await ctx.send("결과는 ", product, "입니다.")
```

`first_int`와 `second_int`에 `: int`를 붙여서 이 parameter들은 정숫값을 받는다고 설정해 두었다. 다만 정수가 아닌 값을 넣지 못하게 막아둘 수는 없어서 error handling은 따로 해야 한다. 더 나아가 parameter에는 단순히 string이나 int 같은 기본적인 type 말고도 길드나 멤버 같은 디스코드 API만의 특수한 type도 들어갈 수 있다.

```python
@bot.command(name='참가일', help="멤버의 서버 참가 날짜를 알려줍니다")
async def joined(ctx, member: discord.Member):
    join_date = member.joined_at.strftime("%Y-%m-%d")
    await ctx.send(f"{member.display_name}님은 {join_date}에 서버에 참가했습니다.")
```

멤버가 길드에 언제 참여했는지를 보여주는 명령어를 만들었다. `discord.Member`를 type으로 설정함으로써 길드에 참여하고 있는 사용자 객체를 받아들이는 변수로 지정했다. 그렇기에 `Member`의 attribute 중 하나인 `joined_at`을 받아와 출력할 수 있다.

<img src="/assets/img/discord bot/2_3.png" alt="2. 명령어에 Parameter 추가하기 — 화면 예시" style="display: block; margin-left: auto; margin-right: auto; width: 60%;">

이런 식으로 `Member`가 현재 길드에 언제 참가했는지 보여준다. 참고로 `Member.display_name`은 채팅 등 디스코드 인터페이스에 보이는 길드 내 별명, `Member.name`은 사용자명, `Member.id`는 변하지 않는 사용자 고유 ID니, 적재적소에 활용할 수 있도록 하자.

### 3. 명령어 Exception 관리하기

```python
@multiply.error
async def multiply_error(ctx, error):
    if isinstance(error, commands.BadArgument):
        await ctx.send("오류: 정수 두 개를 입력해 주세요.")
```

확장 라이브러리의 장점이 여기 또 있다. `Command`의 **exception을 넘겨받아** 따로 error handling을 할 수 있는 건데, 위의 경우 argument가 정해진 type과 다르게 주어질 때 발생하는 `BadArgument`를 처리하고 있다. 

> `Commands`에서 발생할 수 있는 exception 목록은 [여기](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?error#exceptions)서 확인할 수 있다.
{: .prompt-info}

![3. 명령어 Exception 관리하기 — 화면 예시](/assets/img/discord%20bot/2_4.png) | ![3. 명령어 Exception 관리하기 — 화면 예시](/assets/img/discord%20bot/2_5.png)

정상적으로 정수가 주어졌을 때와 그렇지 않아 exception이 발생했을 때 각각 다른 응답을 하는 것을 볼 수 있다. 

선택지 중 하나를 고르게 하면 입력 실수도 줄일 수 있다. 이 방법은 나중에 슬래시 명령어를 다룰 때 써 보자.

## 부록

### i. 전체 코드
<details>
<summary>코드 보기</summary>
<div markdown="1">

```python
# bot.py
import os, discord
from discord.ext import commands
from dotenv import load_dotenv

load_dotenv()
TOKEN = os.getenv('BOT_TOKEN')

intents = discord.Intents.all()

bot = commands.Bot(command_prefix='$', intents=intents)

@bot.event
async def on_ready():
    print(f'{bot.user}(으)로 접속했습니다.')

@bot.command(name='hello', help="인사를 합니다")
async def hello(ctx):
    await ctx.send("Hello!")

@bot.command(name='곱하기', help="숫자 두 개를 곱합니다")
async def multiply(ctx, first_int: int, second_int: int):
    await ctx.send(f"결과는 {product}입니다.")
        
@bot.command(name='참가일', help="멤버의 서버 참가 날짜를 알려줍니다")
async def joined(ctx, member: discord.Member):
    join_date = member.joined_at.strftime("%Y-%m-%d")
    await ctx.send(f"{member.display_name}님은 {join_date}에 서버에 참가했습니다.")

@multiply.error
async def multiply_error(ctx, error):
    if isinstance(error, commands.BadArgument):
        await ctx.send("오류: 정수 두 개를 입력해 주세요.")

bot.run(TOKEN)
```
</div>
</details>

### ii. 폴더 구조

```tree
📦Discord Bot
 ┣ 📜.env
 ┗ 📜bot.py
```

### iii. 깃허브 리포지토리

<https://github.com/sunwoo-j/discord-bot-diy>