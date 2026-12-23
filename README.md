<div align="center">

<img src="assets/icon-128.png" width="96" height="96" alt="Nova Homepage icon" />

# Nova Homepage

**A beautiful, private new-tab page for Chrome.**
No accounts, no tracking, no servers — just your data, on your device.

[Live site](https://drummingbird1.github.io/nova-privacy/) · [Privacy policy](https://drummingbird1.github.io/nova-privacy/privacy.html) · [Releases](https://github.com/DrummingBird1/nova-privacy/releases)

🗺️ [Roadmap](ROADMAP.md)

<b>English</b> · <a href="README.he.md">עברית</a> · <a href="docs/readme/README.ar.md">العربية</a> · <a href="docs/readme/README.ru.md">Русский</a> · <a href="docs/readme/README.de.md">Deutsch</a> · <a href="docs/readme/README.fr.md">Français</a> · <a href="docs/readme/README.es.md">Español</a> · <a href="docs/readme/README.pt.md">Português</a> · <a href="docs/readme/README.it.md">Italiano</a> · <a href="docs/readme/README.nl.md">Nederlands</a> · <a href="docs/readme/README.pl.md">Polski</a> · <a href="docs/readme/README.tr.md">Türkçe</a> · <a href="docs/readme/README.hi.md">हिन्दी</a> · <a href="docs/readme/README.th.md">ไทย</a> · <a href="docs/readme/README.vi.md">Tiếng Việt</a> · <a href="docs/readme/README.ja.md">日本語</a> · <a href="docs/readme/README.ko.md">한국어</a> · <a href="docs/readme/README.zh-CN.md">简体中文</a>

</div>

---

## What is Nova Homepage?

Nova replaces Chrome's new-tab page with a calm, personal dashboard: a clock, the weather, your tasks, a Pomodoro timer, and a smart search bar, all in one place. Every widget is optional, every color and background is customizable, and the whole thing works in 18 languages with full right-to-left support. Version 3 added a free-form dashboard builder and a built-in productivity hub, version 4 added day planning, goals with a weekly review and four widgets, and version 5 makes focus and calendars reliable and adds a morning start and an evening close.

This repository hosts the project's public-facing site (this README, the [landing page](https://drummingbird1.github.io/nova-privacy/), and the [privacy policy](https://drummingbird1.github.io/nova-privacy/privacy.html)) via GitHub Pages. It does not contain the extension's source code.

## Features

<img src="assets/shots/en/focus.gif" width="800" alt="Starting a focus session, opening another page and coming back to the right time" />

**New in 5.0:**

- 🎯 **Focus that keeps going** — focus, timer and stopwatch keep the right time when you leave the tab, close it or open several
- 📆 **Up to five calendars** — iCal links from Google Calendar, Outlook, Microsoft 365, iCloud and other servers. Access is requested for one server at a time, and private links stay hidden and on your device
- ⏰ **Reminders in your own words** — times in natural language in 18 languages, with "Done" and "Snooze" in the notification
- 🌅 **A day that starts and ends** — pick up to three tasks in the morning, and move what is left to tomorrow in the evening
- 🔥 **Forgiving habits and more ways to repeat** — mark yesterday, skip, or set a weekly goal; tasks can repeat monthly, on workdays or some days after completion
- 🛟 **Restore points** — daily, and before big changes. No new required permissions, and no website access at install

**New in 4.0:**

- 🗓️ **Day planning** — fits your tasks into the free time between calendar events, by what's overdue, due date and priority. Lock, move, plan again or start a focus session. No AI
- 🏁 **Goals and weekly review** — link tasks and habits to a goal, see what moved, and write a weekly review, with a gentle reminder once a week
- 🧰 **Four new widgets** — forecast (hourly and 7 days), calculator and conversions (offline, no currencies), reading list (does not fetch the saved pages) and breathing break. Off by default
- 🪄 **First-run setup and ready-made layouts** — a four-step wizard you can finish at any step, and five layouts in the widget gallery, with confirmation and undo
- ✨ **AI task steps and an experimental Ask tab** — steps are previewed before they are added. In Ask you consent per provider and per category, everything is off by default and notes are never included. Neither has been tested yet with a real provider or Chrome's on-device model
- 🛠️ **Safer storage and fixes** — if reading storage fails, Nova does not write over your data. No new permissions

**New in 3.2:**

- ☁️ **Optional cloud AI with your own key** (Claude, OpenAI or Gemini), off by default
- 📝 **AI for notes** — summarize, improve wording or extract tasks
- ⚙️ **Search in Settings**, per-category reset, and item-by-item merging of edits made in several tabs
- 🎨 **A new visual identity**, and stock quotes now come from Yahoo Finance

**New in 3.1:**

- 🌍 **Smart add in your language** — dates, priorities and repeats are understood in all **18 languages**, and the `!` and `@` shortcuts work in every one
- 🖨️ **Print your day** — `Ctrl+P` (or "Print today's page" in the command palette) prints a clean black-and-white sheet with the daily focus, tasks (overdue, due today and undated), habits and calendar events. In guest mode or while Nova is locked, nothing personal is printed
- 🖼️ **A background for each profile** — every saved profile remembers its own uploaded background image and brings it back when you switch
- 🛠️ **Polish and fixes** — text on the automatic backgrounds now meets WCAG AA contrast, plus fixes to the calendar card, narrow task cards and more resilient data. No new permissions

**New in 3.0:**

- 🧩 **Dashboard builder** — switch to a **free grid** (a 12×8 canvas) and drag and resize every widget anywhere, with Alt+Arrow keys as a keyboard alternative. A visual **widget gallery** turns widgets on and off, the **theme studio** saves your look as a named theme you can share with a copyable code, and **background effects** (stars, particles, aurora, rain, snow, seasonal) plus adjustable glass add some life
- 📋 **Productivity hub** — one click from the top bar: a **daily briefing**, a **weekly planner** (drag tasks between days), a **kanban board** with projects, **insights** (streaks, charts and a 12-week heatmap), a **journal** with daily prompts, and **goals** with steps and numeric tracking
- 🧠 **Smart add, on your device** — type `call mom tomorrow urgent` and the date, priority, #tags and +projects are understood (English and Hebrew in 3.0, all 18 languages since 3.1, no AI needed). If your Chrome has built-in AI, you can also polish the briefing, summarize notes and add tasks with AI. It all runs on your device, only after you explicitly download the model, and availability depends on your Chrome version and hardware
- 💾 **Automatic folder backup** — pick a folder and Nova saves a daily backup file there and keeps the last seven (Chrome and Edge)
- 🎉 **What's new & guided tour** — a short window after each update, and a five-step tour for new features

**Everything else:**

- 🕐 **Clock & greeting** — 12/24-hour, with a personal greeting by time of day
- 🎯 **Daily focus** — one main goal for today, resets each morning
- 🔍 **Smart search** — Google / Bing / DuckDuckGo / Brave / a custom engine, autocomplete, an inline calculator, unit converter, currency conversion, and time-zone lookup (`12*30`, `5 km to miles`, `100 usd to eur`, `time in Tokyo`), smart reminders that create a task (`remind me tomorrow at 9 to call Dan`), and `!bang` shortcuts
- 🌤️ **Live weather** — via Open-Meteo, by location or city, with UV index, a rain hint, and a 3-day forecast; backgrounds can react to it too (rain/snow/storm)
- ✅ **Tasks** — priorities, due dates, subtasks, recurring tasks, **#tags with filtering**, **reminder notifications**, drag to reorder, undo on delete, **linked Pomodoro sessions**
- 🔥 **Habit tracking** — daily streaks, **achievement badges**, an expandable **70-day heatmap**, **negative habits** (`!avoid`), and optional daily reminders
- 🍅 **Pomodoro timer** — configurable focus/break lengths, **ready-made presets** (classic/deep work/90-min), **task linking**, background sounds, real background notifications, weekly stats
- 📝 **Notes** — multiple notes with Markdown support, an **interactive checklist**, a live word count, and **PIN-lock** for privacy
- ⏱️ **Timer & stopwatch**, 🙂 **daily mood tracker**, 💧 **water intake**, 📰 **RSS/Atom news**, 📅 **upcoming calendar events** (`.ics`), 🗓️ **on this day in history**, 💹 **stocks & crypto tickers** (with **sparklines and price alerts**), 🌍 **world clocks**, ⏳ **countdowns**, ⚡ **quick access** to bookmarks and recent tabs
- 🔗 **Quick links with folders**, and **search across your open tabs**
- 🎨 **Deep customization** — 10 theme presets with live preview (including minimal/neon/retro/glass), a **custom font** from Google Fonts, gradients, a **live animated wallpaper**, a photo-of-the-day background, your own uploaded image, accent colors (including auto-detected from your background), a weekend color variant, **widgets-only mode** (hides the background entirely), compact mode, zen mode, an **alternate calendar** in the clock (Hebrew/Islamic/Chinese)
- ♿ **Accessibility** — a high-contrast mode, global text size, and a **free-form layout editor** with keyboard support (Alt+Arrow keys), not just drag-and-drop
- 🏆 **Progress (optional)** — XP and levels, 10 achievements, a rotating daily challenge
- ⌨️ **Command palette** (`Ctrl/Cmd+K`) for fast navigation, and every keyboard shortcut can be rebound in Settings
- 🔒 **Privacy & security** — a **whole-screen PIN lock**, a one-click **guest mode** that hides personal widgets, and a **password-protected encrypted backup** (AES-256-GCM, entirely local)
- 💾 **Backup, sync & sharing** — a compact **copy/paste transfer code** between devices, **named profiles** to switch setups (e.g. Work/Personal), and a **shareable day-summary image** (PNG)
- ⚡ **Performance** — optional widgets (crypto/stocks/RSS/calendar/on-this-day) are **lazy-loaded** only when turned on, plus a **battery saver** mode
- 🌍 **18 languages** with full RTL support: English, Hebrew, French, Spanish, German, Russian, Arabic, Portuguese, Japanese, Korean, Chinese, Hindi, Italian, Dutch, Polish, Turkish, Thai, Vietnamese
- 🔒 **100% local** — settings sync only through your own `chrome.storage.sync`; nothing is ever sent to a Nova server, because there isn't one

## Install

Nova Homepage is available on the [Chrome Web Store](https://chromewebstore.google.com/detail/nova-%E2%80%94-my-homepage/imkkbleomhifdfgbnipinlbpmcemfbdp). The [live site](https://drummingbird1.github.io/nova-privacy/) has more details, and the notes for every version are on the [Releases](https://github.com/DrummingBird1/nova-privacy/releases) page.

## Privacy

All your data — settings, tasks, notes, habits — stays on your device (`chrome.storage`) or syncs only through your own Google account via Chrome's built-in sync. Nova has no backend and no analytics. Weather, crypto prices, and background photos are fetched directly from their providers (Open-Meteo, CoinGecko, Picsum) only while those features are on. Weather is on by default and can be turned off. Full details: [privacy policy](https://drummingbird1.github.io/nova-privacy/privacy.html).

## Version history

See [Releases](https://github.com/DrummingBird1/nova-privacy/releases) for what changed in each version.

## Contact

Found a bug or have a suggestion? [Open an issue](https://github.com/DrummingBird1/nova-privacy/issues).

---

<div align="center">© 2026 Nova Homepage. All data stays on your device.</div>

<!-- solvaris-links:start -->

---

<p align="center">
  <b>Made by Solvaris</b><br>
  <a href="https://solvaris-website.pages.dev/projects/nova/">Project page</a> · <a href="https://solvaris-website.pages.dev/">More apps, games and extensions</a>
</p>

<p align="center">
  <a href="https://www.youtube.com/@solvaris-studio"><img src="https://img.shields.io/badge/YouTube-FF0000?logo=youtube&amp;logoColor=white" alt="YouTube"></a>
  <a href="https://www.instagram.com/sol.varis/"><img src="https://img.shields.io/badge/Instagram-E4405F?logo=instagram&amp;logoColor=white" alt="Instagram"></a>
  <a href="https://www.tiktok.com/@solvaris1"><img src="https://img.shields.io/badge/TikTok-000000?logo=tiktok&amp;logoColor=white" alt="TikTok"></a>
</p>

<p align="center">
  This project is free. If it helps you, you can support its development:
</p>

<p align="center">
  <a href="https://ko-fi.com/solvaris1"><img src="https://img.shields.io/badge/Ko--fi-FF5E5B?logo=kofi&amp;logoColor=white" alt="Ko-fi"></a>
  <a href="https://buymeacoffee.com/solvaris"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?logo=buymeacoffee&amp;logoColor=black" alt="Buy Me a Coffee"></a>
  <a href="https://www.patreon.com/c/Solvaris"><img src="https://img.shields.io/badge/Patreon-FF424D?logo=patreon&amp;logoColor=white" alt="Patreon"></a>
</p>

<!-- solvaris-links:end -->
