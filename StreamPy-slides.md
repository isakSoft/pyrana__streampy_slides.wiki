# (Slide 1) - StreamPy - Real time data receiver

- Two main components:
    - Data provider (crypto exchange - [okex](https://www.okex.com/docs/en/))
    - Data receiver (StreamPy)      
- Main idea:
    - Data provider has a list of channels (topics) that broadcast data for the crypto market.
    - StreamPy subscribes to any of the channels and listens for data to be broadcasted
- Main packages:
    - asyncio
    - websocket

## Selecting operating system

- Windows 7, 8, 10 (Drop it - wait for WSL 2)
- MacOS whatever (Good, but too expensive)

### Python LOVES Linux (Ubuntu/Fedora/Mint/Centos)

---
# (Slide 2) - Python environment karma

![Python environment](https://imgs.xkcd.com/comics/python_environment.png)

---

## Solution to this karma:
- pyenv: python version manager
    - [Python OS build dependencies](https://github.com/pyenv/pyenv/wiki)
- pipenv: python package manager with virtual environment
    - HINT: Pip upgrade => ```pip install --upgrade pip``` in case permission error received run the command with `--user` as ```pip install --upgrade --user pip```

---

# (Slide 3) - asyncio + websocket = streampy

Python version used is 3.6.8.

## asyncio

==> Prone to changes <==

`At the heart of async IO are coroutines.`

- Coroutines: A coroutine is a function that can suspend its execution before reaching return, and it can indirectly pass control to another coroutine for some time.
- Tasks: Tasks are a wrapper around coroutine objects. When you write await coroutine_object you essentially schedule a wrapper task to be run on the event loop immediately.
- Futures: A Future is an object that is supposed to have a result in the future. A Task is a subclass of Future that wraps a coroutine.

```python
import asyncio

async def compute(x, y):
    print("Compute %s + %s ..." % (x, y))
    await asyncio.sleep(1.0)
    return x + y

async def print_sum(x, y):
    result = await compute(x, y)
    print("%s + %s = %s" % (x, y, result))

loop = asyncio.get_event_loop()
loop.run_until_complete(print_sum(1, 2))
loop.close()
```
![](https://docs.python.org/3.6/_images/tulip_coro.png)

### ilo_pinci_master_piece:
>
    Chess master Judit Polgár hosts a chess exhibition in which she plays multiple amateur players. She has two ways of conducting the exhibition: synchronously and asynchronously.

    Assumptions:

        24 opponents
        Judit makes each chess move in 5 seconds
        Opponents each take 55 seconds to make a move
        Games average 30 pair-moves (60 moves total)

    Synchronous version: Judit plays one game at a time, never two at the same time, until the game is complete. Each game takes (55 + 5) * 30 == 1800 seconds, or 30 minutes. The entire exhibition takes 24 * 30 == 720 minutes, or 12 hours.

    Asynchronous version: Judit moves from table to table, making one move at each table. She leaves the table and lets the opponent make their next move during the wait time. One move on all 24 games takes Judit 24 * 5 == 120 seconds, or 2 minutes. The entire exhibition is now cut down to 120 * 30 == 3600 seconds, or just 1 hour. 


>

                Miguel Grinberg’s 2017 PyCon talk
            [Source](https://youtu.be/iG6fr81xHKA?t=4m29s)

Let's interpret the example below:

```python
async funcA():
    # TODO: Gues what
    pass

# Coroutine sample 1
async funcB():
    # TODO: add logic before coroutine func A
    result = await funcA() 
    # TODO: add logic after coroutine func A

# Coroutine sample 2
async funcB():
    # TODO: add logic before coroutine object A
    result = funcA()
    # TODO: add logic after coroutine object A
```

## [websocket]

A WebSocket connection allows full-duplex communication between a client and server so that either side can push data to the other through an established connection.

### Why websocket
KISS: HTTP is not meant for keeping open a connection

## Strongly typed PL ? (Java, C#)
NO problem [mypy](https://github.com/python/mypy) is here to help ...

## Bonuses (No money just tips... )
[Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)

# (Slide 4) - Python resources
- [asciinema](https://asciinema.org/)
- [Python resources](https://realpython.com)
- [Awesome python](https://github.com/vinta/awesome-python)
- [pyenv](https://github.com/pyenv/pyenv)
- [pipenv]
- [Python build dependencies](https://github.com/pyenv/pyenv/wiki)

# asyncio resources
- [Concurrency and multithreading](https://docs.python.org/3/library/asyncio-dev.html#asyncio-multithreading)

---

## Thank you @ AI
