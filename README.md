<div align="center">

<img src="docs/banner.jpg" alt="Nova Suite: Novacane Studios. Nova Bot, Nova Agent, Nova Club, Nova Calendar, Nova Notes, Nova Observatory" width="100%">

**Everything that runs Novacane Studios.**\
**Plus the little universe of tools around it.**\
The chat assistant and bookings.\
The staff and members' apps.\
Cosmic tools too, all in one home.

![Repos](https://img.shields.io/badge/repos-8-B01D68?style=flat-square) ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers%20%2B%20D1-7A1F86?style=flat-square) ![Claude](https://img.shields.io/badge/AI-Claude-25194D?style=flat-square) ![Android](https://img.shields.io/badge/Android-Kotlin%20%2B%20Compose-FF5FA8?style=flat-square)

</div>

---

## The suite

<table>
<tr>
<td width="50%" valign="top">

### ✦ [Nova Bot](https://github.com/tuniveza/nova-bot)
**The studio's assistant.**\
**It is the back end too.**\
It chats on novacane.co.uk.\
It answers with Claude.\
It opens a booking card.\
The deposit always comes first.\
It sends enquiries and alerts.\
It runs Nova Hub's API.\
Nova Hub is the staff app.\
It runs Nova Club's API too.

`Cloudflare Workers` `D1` `Claude` `Acuity` `Web Push`

<a href="https://github.com/tuniveza/nova-bot"><img src="https://raw.githubusercontent.com/tuniveza/nova-bot/main/docs/media/hero.jpg" alt="Nova Bot's chat window on the studio website"></a>

</td>
<td width="50%" valign="top">

### ✦ [Nova Agent](https://github.com/tuniveza/nova-agent)
**Chat, planner and hands.**\
**It runs on the studio PC.**\
Chat with Claude.\
Ask about the studio.\
Plan Nova Missions and Quests.\
From a second to forever.\
Pings reach Nova Hub's phones.\
Every suite app opens in it.\
It does staff jobs in Acuity.\
A Playwright helper does them.\
The helper heals itself.

`TypeScript` `Hono` `Playwright` `Claude` `systemd`

<a href="https://github.com/tuniveza/nova-agent"><img src="https://raw.githubusercontent.com/tuniveza/nova-agent/main/docs/media/hero.jpg" alt="Nova Agent: the rail, the chat in the middle and today's plan"></a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ✦ [Nova Club](https://github.com/tuniveza/nova-club)
**The members' Android app.**\
Memberships and perks.\
A moon-phase booking calendar.\
It shows free studio times.\
It is live from Nova Bot.

`Kotlin` `Jetpack Compose` `Android`

<a href="https://github.com/tuniveza/nova-club"><img src="https://raw.githubusercontent.com/tuniveza/nova-club/main/docs/media/hero.jpg" alt="Nova Club's home, booking and membership screens"></a>

</td>
<td width="50%" valign="top">

### ✦ [Nova Notes](https://github.com/tuniveza/nova-notes)
**A note editor.**\
**It writes centre-outwards.**\
Writing like Google Docs.\
Centred by default.\
Six themes.\
Import Word, Markdown, HTML.\
Send notes to Google Docs.\
Installable and works offline.

`PWA` `Vanilla JS` `IndexedDB` `Google Drive API`

**[Open Nova Notes →](https://nova-notes.novacane-studio.workers.dev)**

<a href="https://github.com/tuniveza/nova-notes"><img src="https://raw.githubusercontent.com/tuniveza/nova-notes/main/docs/media/hero.jpg" alt="Nova Notes with the welcome note open"></a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ✦ [Nova Calendar](https://github.com/tuniveza/nova-calendar)
**A cosmic calendar.**\
Note cards and day cards.\
They sit under the real sky.\
Moon phases and seasons show.\
Meteor showers show too.\
Each note gets a space picture.\
Installable and works offline.

`PWA` `Vanilla JS` `Canvas` `Meeus astronomy`

**[Open Nova Calendar →](https://nova-calendar.novacane-studio.workers.dev)**

<a href="https://github.com/tuniveza/nova-calendar"><img src="https://raw.githubusercontent.com/tuniveza/nova-calendar/main/docs/media/month.jpg" alt="Nova Calendar's month view"></a>

</td>
<td width="50%" valign="top">

### ✦ [Nova Observatory](https://github.com/tuniveza/nova-observatory)
**Every project in one sky.**\
A dashboard of every project.\
It scans each one's size.\
It reads languages and goals.\
It reads the vision too.\
Each gets screenshots.\
Each gets a demo video.

`Node` `Playwright` `ffmpeg`

<a href="https://github.com/tuniveza/nova-observatory"><img src="https://raw.githubusercontent.com/tuniveza/nova-observatory/main/docs/media/overview.jpg" alt="Nova Observatory's overview"></a>

</td>
</tr>
</table>

### ✦ [Nova Index](https://github.com/tuniveza/nova-index)
**Everything the suite remembers, in one place.**\
One shared memory for every Nova app.\
Conversations go in.\
Small files of one-line facts come out.\
They cover studio, staff and customer.\
Each app reads back only what a turn needs.\
Browse it, watch it grow and edit a line.\
Approve what's learned about customers.

`Cloudflare Workers` `D1` `Claude` `PWA`

<a href="https://github.com/tuniveza/nova-index"><img src="https://raw.githubusercontent.com/tuniveza/nova-index/main/docs/media/browse.jpg" alt="Nova Index's Browse screen" width="860"></a>

### ✦ Nova Portal
**One sign-in for the whole suite.**\
**And a planet for everyone.**\
Sign in once for Nova Hub, Nova Index and the admin pages.\
Admins invite the crew by link.\
Each person gets a unique planet, drawn from their id.\
It is their badge across the suite.\
It is the face of their own Nova Index partition.

`Cloudflare Workers` `D1` `PBKDF2` `Generative SVG`

<img src="docs/portal-planets.jpg" alt="48 generated planets: gas giants, ocean, molten, ice and rocky worlds" width="860">

### ✦ The Nova Manual
**How every Nova app works, on every Nova app.**\
A book button sits beside the Portal badge.\
It opens one panel for the whole suite.\
You can also press **?** anywhere.\
For each app it has a **Guide** and **How it's built**.\
Each app has its **History** as a timeline.\
**What's new** shows the last week's changes.\
It also shows what's being worked on right now.\
You can search all of it.\
The manual is made from each project's README and git history.\
So it keeps up as the suite changes.\
Nova Portal makes it with `node scripts/build-manual.mjs`.

`Web component` `Shadow DOM` `Generated from READMEs and git`

## How it fits together

```mermaid
flowchart TB
  site["novacane.co.uk<br/>chat widget · booking card"] -->|chats · bookings| bot
  bot["✦ Nova Bot<br/>Cloudflare Worker + D1 + Claude"]
  bot <-->|staff jobs · alerts| agent["✦ Nova Agent<br/>browser helper on the studio PC"]
  agent -->|admin pages| acuity[("Acuity<br/>the studio's booking system")]
  site -.->|pay the deposit · book| acuity
  bot <-->|times · bookings · alerts| acuity
  bot -->|alerts · staff chat| hub["Nova Hub<br/>staff phone app (served by Nova Bot)"]
  bot -->|busy times| club["✦ Nova Club<br/>members' Android app"]
  bot <-->|memory: facts in, context out| index["✦ Nova Index<br/>the suite's shared memory"]
  agent <-->|memory| index
  hub -->|browse · edit · approve| index
  portal["✦ Nova Portal<br/>one sign-in · planets"] -->|session| hub
  portal -->|session · your partition| index
  subgraph tools["Standalone tools"]
    task["✦ Nova Calendar"]
    notes["✦ Nova Notes"]
    obs["✦ Nova Observatory"]
  end
  notes -->|export| gdocs[("Google Docs")]
  obs -.->|scans| bot & agent & club & task & notes
```

**The booking rule:** the deposit is paid first.\
Nothing is ever booked before that.\
Nova Bot checks the time and fills in the details.\
Then the customer pays on Acuity's own booking page.\
Paying is what makes the booking.

## Get everything

Each project is its own repo, linked here as a git submodule:

```sh
git clone --recurse-submodules https://github.com/tuniveza/nova-suite.git
cd nova-suite

# later: bring every project up to its latest version
git submodule update --remote --merge
```

- **[nova-bot](https://github.com/tuniveza/nova-bot)** in `nova-bot/`: chat, bookings, Nova Hub's back end.\
  Run it: `npm install && npm run sandbox`
- **[nova-agent](https://github.com/tuniveza/nova-agent)** in `nova-agent/`: the Acuity browser helper.\
  Run it: see its README (it needs an Acuity login).
- **[nova-club](https://github.com/tuniveza/nova-club)** in `nova-club/`: the members' Android app.\
  Run it: open it in Android Studio.
- **[nova-calendar](https://github.com/tuniveza/nova-calendar)** in `nova-calendar/`: a cosmic calendar (PWA).\
  Run it: [use it online](https://nova-calendar.novacane-studio.workers.dev), or open `index.html`.
- **[nova-notes](https://github.com/tuniveza/nova-notes)** in `nova-notes/`: a note editor (PWA).\
  Run it: [use it online](https://nova-notes.novacane-studio.workers.dev), or `python3 -m http.server`.
- **[nova-observatory](https://github.com/tuniveza/nova-observatory)** in `nova-observatory/`: the dashboard.\
  Run it: `npm install && npm run scan`
- **[nova-index](https://github.com/tuniveza/nova-index)** in `nova-index/`: the suite's shared memory.\
  Browse, edit and approve it.\
  Run it: [use it](https://novacane-worker.novacane-studio.workers.dev/app/memory/) (Nova Portal sign-in).
- **nova-portal** (coming): one sign-in for the suite.\
  It gives everyone a planet.\
  Run it: [use it](https://novacane-worker.novacane-studio.workers.dev/portal/).

Every repo has its own README.\
Each has screenshots, a demo and set-up notes.

## The look

The whole suite shares one visual language.\
It is taken from novacane.co.uk:
- **Archivo** (wide, 900) for display and **Saira** for reading.
- Magenta and purple nebulae, star fields and constellations.
- Six shared colour themes.\
  **Novacane** (magenta), **Solar Flare** (red-orange), **Pulsar** (cyan).\
  **Aurora** (green and violet), **Eclipse** (gold), **Quasar** (ultraviolet).

---

<p align="center"><sub>Made for <b>Novacane Studios</b> · All rights reserved</sub></p>
