# 🤖 Aiogram Password Generator

<div align="center">

**A single-file Telegram bot that hands out 28-character passwords**

Built on the aiogram 2.x API with a reply-keyboard interface and a one-user admin statistics panel. No database, no external services — just `main.py`.

[![Python](https://img.shields.io/badge/Python-3.9-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![aiogram](https://img.shields.io/badge/aiogram-2.x-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://docs.aiogram.dev/)
[![Telegram Bot API](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://core.telegram.org/bots/api)
[![Runtime](https://img.shields.io/badge/runtime-python--3.9.7-FBF0DF?style=for-the-badge&logo=python&logoColor=black)](runtime.txt)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue?style=for-the-badge)](LICENSE)

[Features](#-features) · [How it works](#-how-it-works) · [Install](#-requirements--installation) · [Admin panel](#-usage--admin-panel) · [Security](#-security-considerations)

</div>

---

> **Status: reference implementation.** `main.py` as committed contains three empty `admin =` assignments (lines 14, 52, 86). Python raises `SyntaxError: invalid syntax` at line 14 before any bot code runs. Fill in the token and the admin ID as described in [Requirements & Installation](#-requirements--installation) to start it.

---

## 📑 Table of Contents

- [Features](#-features)
- [How it works](#-how-it-works)
- [Project Structure](#-project-structure)
- [Requirements & Installation](#-requirements--installation)
- [Usage & Admin panel](#-usage--admin-panel)
- [Security considerations](#-security-considerations)
- [License](#-license)

---

## ✨ Features

| Capability | Trigger | Behaviour |
| :-- | :-- | :-- |
| **Generate a password** | «Сгенерировать» button or `/gen` | Builds one 28-character password and sends it as an HTML `<code>` block. |
| **Fixed character set** | `chars` constant | 25 lowercase letters (the letter `m` is absent), 26 uppercase letters, 10 digits — 61 symbols total. |
| **Help** | «Помощь» button or `/help` | Replies with a one-line instruction pointing at the generate button. |
| **Source link** | «Исходный код» button or `/sourse` | Replies with the upstream GitHub URL hard-coded in the handler. |
| **Admin entry** | `/adm` | Compares the sender's chat ID with the hard-coded admin ID and opens the admin keyboard. |
| **Usage statistics** | «Статистика» button | Reports four counters: starts, generated passwords, help views, source views. |
| **Blocked-bot handling** | `BotBlocked` error handler | Prints the update and the exception to stdout and returns `True`. |

The counters are plain module-level integers. They live only in the running process and reset to zero on every restart.

---

## 🔄 How it works

```mermaid
flowchart TD
    U[Telegram user] -->|"/start"| S[start handler]
    S -->|"sstart += 1"| C[(in-memory counters)]
    S -->|"[LOG] to admin chat"| A[Admin chat]
    S -->|"greeting + reply keyboard"| U

    U -->|"«Сгенерировать» or /gen"| G[generate handler]
    G -->|"sgenerate += 1"| C
    G --> L["28 × random.choice(chars)"]
    L --> P["password, 28 chars"]
    P -->|"HTML: Твой пароль + code block"| U
    P -.->|"send fails"| F["plain text: label, then password"]
    F --> U

    U -->|"/adm"| AD{"chat.id == admin?"}
    AD -->|"yes"| K["admin keyboard: «Статистика»"]
    AD -->|"no"| X[no reply]
    K -->|"«Статистика»"| ST["four counters to admin chat"]
```

Request flow:

1. The user sends `/start`; the handler increments the start counter, messages the admin chat with the user ID, and replies with a reply keyboard holding «Сгенерировать» and a row of «Помощь» / «Исходный код».
2. The user taps «Сгенерировать» (or sends `/gen`); the handler increments the generation counter and enters a nested loop: `number = 1` outer iteration, `length = 28` inner iterations.
3. Each inner iteration appends `random.choice(chars)`, producing a 28-character string.
4. The password is sent as `"Твой пароль: <code>{}</code>"` with `ParseMode.HTML`. If that send raises, the handler falls back to two plain-text messages: the label, then the bare password.
5. `/adm` is available only when `message.chat.id` equals the hard-coded `admin` value. A matching user gets the admin keyboard; everyone else gets no response.
6. «Статистика» repeats the same ID check and then sends the four counters to the admin chat.

---

## 📂 Project Structure

```text
Aiogram-Password-Generator/
├── main.py            # the whole bot: handlers, keyboards, generator, counters
├── requirements.txt   # aiogram, telegram, asyncio — all unpinned
├── runtime.txt        # python-3.9.7 (Heroku-style runtime hint)
├── start.bat          # Windows launcher: `py main.py` then `pause`
├── README.md          # this file
└── LICENSE            # GNU General Public License v3.0
```

There is no package, no test suite, no CI configuration, and no persistence layer. `main.py` imports `time`, `asyncio`, `ReplyKeyboardRemove`, and the inline-keyboard classes without using them.

---

## ⚙️ Requirements & Installation

| Requirement | Version | Why |
| :-- | :-- | :-- |
| Python | 3.9 (pinned as `python-3.9.7` in `runtime.txt`) | Runtime the project targets. |
| aiogram | **2.x only** | The code uses `Dispatcher(bot)`, `@dp.message_handler`, and `executor.start_polling` — all removed in aiogram 3. |
| `telegram` package | any version exposing `ParseMode` | Imported for the `ParseMode.HTML` constant only. |
| Bot token | — | Issued by [@BotFather](https://t.me/BotFather). |
| Admin user ID | — | Numeric Telegram user ID stored in the source. |

`requirements.txt` lists `aiogram`, `telegram`, and `asyncio` with no version pins. An unpinned install now resolves aiogram 3.x, which cannot run this code, and `asyncio` is part of the standard library rather than a dependency of this project. Install the 2.x line explicitly:

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install "aiogram<3"
```

Then complete the three placeholders that currently stop the file from parsing:

| Line | Current state | What to put there |
| :-- | :-- | :-- |
| 13 | `bot = Bot(token="ВАШ ТОКЕН СЮДА")` | Your bot token, replacing the placeholder string. |
| 14 | `admin = ` | Your numeric Telegram user ID, e.g. `admin = 123456789`. |
| 52 | `admin = ` (inside the `/adm` handler) | The same numeric ID. |
| 86 | `admin = ` (inside the statistics branch) | The same numeric ID. |

Start the bot:

```bash
python main.py
```

On Windows, `start.bat` runs `py main.py` and then pauses. The process uses long polling (`executor.start_polling(dp, skip_updates=True)`), so no public IP, webhook, or TLS certificate is needed.

> **Note:** the previous README pointed at line 81 for the third ID. The blank assignment is actually on line 86; lines 14, 52, and 86 are the three places to edit.

---

## 💬 Usage & Admin panel

| Command | Reply button | Handler effect |
| :-- | :-- | :-- |
| `/start` | — | Greets the user, increments the start counter, logs the user ID to the admin chat. |
| `/gen` | «Сгенерировать» | Generates and sends one 28-character password. |
| `/help` | «Помощь» | Sends the one-line usage hint. |
| `/sourse` | «Исходный код» | Sends the upstream repository URL. |
| `/adm` | — | Opens the admin keyboard if the sender is the configured admin. |
| — | «Статистика» | Sends the four counters to the admin chat. |

The admin panel is intentionally minimal:

| It can | It cannot |
| :-- | :-- |
| Show total starts, passwords generated, help views, and source views. | List users, reset counters, broadcast messages, change the password length or character set, or review generated passwords. |

Two behavioural details matter when operating it:

- **Private chats only.** The check compares `message.chat.id`, not `message.from_user.id`. In a group chat the chat ID is the group's negative ID, so the admin check can never match there.
- **Counters are per-process.** A restart wipes the statistics; nothing is written to disk.

---

## 🔒 Security considerations

This is a small reference bot, and its security posture should be read as such. The points below are properties of the committed code, not hypotheticals.

| Area | Implementation | Assessment |
| :-- | :-- | :-- |
| **Password randomness** | `random.choice(chars)` from Python's `random` module | **Not a cryptographic generator.** `random` is a Mersenne Twister PRNG; use `secrets.choice` for anything a user will actually rely on. |
| **Bot token** | `bot = Bot(token="ВАШ ТОКЕН СЮДА")` at line 13 | **Hard-coded in source.** There is no environment variable and no `.env` loader. A real token committed here stays in git history. |
| **Admin authorization** | `if user_id == admin` with an integer literal | **A single hard-coded ID, with no roles, no audit trail, and no rate limit.** Telegram supplies `chat.id`, so another user cannot forge it, but whoever controls that account — or edits the source — owns the panel. |
| **Password delivery** | Ordinary Telegram message, HTML `<code>` formatting | **Stored in chat history.** `<code>` is presentation, not encryption; the password remains in the conversation. |
| **Persistence** | Four module-level counters | Passwords are never stored — good — but statistics vanish on restart. |
| **Character set** | 61 symbols; lowercase `m` is missing, digit `0` is present | The keyspace is about 61²⁸ ≈ 10⁵⁰, yet the effective unpredictability is bounded by the PRNG, not the keyspace. The missing `m` looks accidental. |
| **Abuse controls** | None | Any user can call `/gen` or `/start` in a loop; there is no throttling or per-user quota. |
| **Provenance** | The source button links to `httpshotmaker/Aiogram-Password-Generator` | The in-bot link identifies the upstream project this copy derives from. Audit that code before deploying a modified bot. |

If you intend to use this beyond a demo, at minimum: replace `random` with `secrets`, move the token and admin ID out of the source into environment variables, and treat every generated password as compromised once it has been sent through a chat you do not control.

---

## 📜 License

Released under the **GNU General Public License v3.0**. The full text is in [LICENSE](LICENSE). If you distribute a modified version, the GPL requires you to make the corresponding source available under the same license.

The bot's «Исходный код» button points to the upstream project `httpshotmaker/Aiogram-Password-Generator`; this repository is a copy maintained by [@4q4r](https://github.com/4q4r).
