# Driftline

**An AI project workspace that finds delays in team chat and shows which tasks will slip, by how much, and why.**

[![CI](https://github.com/saiklonee/driftline/actions/workflows/ci.yml/badge.svg)](https://github.com/saiklonee/driftline/actions/workflows/ci.yml)

[Explore without an account](https://driftline-project.vercel.app/explore) | [How it works](#how-it-works) | [The 4-page guide](docs/driftline-guide.pdf) | [What I measured](#measured) | [Run it yourself](docs/SETUP.md)

![Ananya writes in the chat that the payment keys are late. The card below her message offers to move the task, and names the three tasks and the project date that move with it.](docs/images/chat-suggestion.png)

Delays are usually mentioned in a chat first, and reach the plan much later. Driftline connects the two:

1. Ananya writes: "The payment keys are late. I need 3 more days to connect everything."
2. The AI finds the delay. Our code calculates which other tasks move, and that the shop opens three days later.
3. A card below the message shows this. One click changes the dates.

Nothing changes without that click, and the audit log remembers which message it came from.

**Hiring, or just curious?** [Explore Driftline in one click](https://driftline-project.vercel.app/explore), no
account needed. You get a filled workspace of your own, with a team, two projects and the chat above.

## What it can do

- **Plan:** projects, tasks on a list or a board, and "this task waits for that one".
- **See delays coming:** the Health page shows what will be late, where the delay begins, and what it pulls along.
- **Work together:** changes, chat and who is here appear at once in every open browser.
- **Let the AI prepare the work:** it finds delays in the chat, makes a plan from a brief, and pulls decisions and tasks out of
  a meeting. A person approves each of them.
- **Keep the files together:** drop PDFs, pictures and Markdown into a project's Docs, up to 4 MB each,
  and sort them into folders such as Design or Contracts.
- **Find things by meaning:** "free delivery" finds "Shipping is free above ₹999".
- **Connect:** a merged GitHub pull request asks whether its task is done. Dates appear in your calendar app. Recordings
  become transcripts.
- **Stay in control:** roles with their own rights, invites, and an audit log of every change.

| The project page explains a delay | Search understands what you mean |
|---|---|
| ![The Health page: this project will be 3 days late, the task where the delay begins, and a timeline in which each task has its own colour and the late part is striped.](docs/images/project-health.png) | ![Searching for "free delivery" finds the decision "Shipping is free above ₹999".](docs/images/search-by-meaning.png) |
| **The board shows who does what** | **Files and folders in Docs** |
| ![A board with the columns To do, In progress and Done. Each task card has its due date and the avatar of the person who does it.](docs/images/board.png) | ![The Docs of a project with the folders Contracts and Design, a meeting with two decisions, and a document.](docs/images/docs-folders.png) |

### Works with Claude

Connect Driftline in Claude (any number of accounts) and ask about delays, projects,
documents and the week. Claude sees what your role allows, and can only suggest a delay,
which a person approves. See [docs/MCP.md](docs/MCP.md).

## Built with

| Part | Tools |
|---|---|
| Web | React 19, TypeScript, Vite, Tailwind CSS, TanStack Query, Radix, GSAP |
| API | Node.js, Fastify, Zod, Drizzle, better-auth, WebSockets |
| Data | Postgres with row-level security and pgvector |
| AI | Groq for reading texts and recordings, and a small model in our own server for search |
| Checks | Vitest, Playwright, GitHub Actions |
| Hosting | Vercel and Neon, on free plans |

## How it works

```mermaid
flowchart LR
  browser["Browser<br/>React"]
  github["GitHub"]
  calendar["Calendar app"]
  subgraph vercel["Vercel"]
    api["API<br/>Fastify"]
    model["Small model<br/>meaning of a text"]
  end
  subgraph neon["Neon"]
    db[("Postgres<br/>row-level security<br/>pgvector")]
  end
  ai["AI service<br/>Groq"]
  mail["Email service<br/>Brevo"]
  browser -- "requests" --> api
  api -- "live changes (WebSocket)" --> browser
  github -- "signed webhook" --> api
  calendar -- "secret link" --> api
  api --> model
  api -- "one transaction for each request" --> db
  db -- "NOTIFY" --> api
  api -- "asks, outside any transaction" --> ai
  api --> mail
```

What happens when you change something:

1. The API checks the login and the form of the request.
2. `withWorkspace(...)` opens a transaction and tells Postgres who you are and which workspace you are in.
   From here on, Postgres itself hides the rows of all other workspaces.
3. The workspace is locked, so changes happen one after the other and get a number.
4. The change and its audit row are saved together, or not at all.
5. Postgres tells all servers, and they tell the open browsers. The audit row is the message.

## Decisions, and what they cost

| Decision | Why | What it costs |
|---|---|---|
| Row-level security as a second wall behind the query filters | A forgotten filter shows nothing, instead of the data of others | Policies are written by hand, and each request needs a transaction |
| Each write locks its workspace | An exact order of changes, so a browser can ask "what came after 41?" | About 70 to 100 changes a second in one workspace |
| The audit log is also the source of the live updates | One truth, and nothing can be missing in one of them | Every change must write exactly one entry with the right fields |
| The AI only fills in a form, and code calculates the dates | Wrong or manipulated answers cannot change data | A person has to click |
| No job queue. The database remembers what is not done yet | Nothing extra to run or to pay for, and a crash loses nothing | Forgotten work starts again only when someone opens the project |
| Search looks at every item, without a vector index | Exact results, and fast enough for 100,000 items | Gets slower with every item. A larger workspace needs an index |
| The model for search runs in our own server | No text leaves the server for a search, and it is free | A larger server, and the first search after a pause waits for the model to load |

## When something fails

| What fails | What happens |
|---|---|
| The server dies while the AI is thinking | The message is read again later. Exactly one card appears. Tested with `kill -9` |
| The live connection is cut | The browser connects again and gets everything it missed, once. Tested with `kill -9` |
| You write a chat message without a network | It waits in the browser and is sent later, once |
| The AI service is down or used up | Everything else works. Messages wait, and the page says so |
| The model for search is missing | Search still finds words |
| Two people save the same document | The second one is told, and both texts are still there |
| GitHub sends news twice or in the wrong order | Older and repeated news changes nothing |
| A message gives orders to the AI | At worst a wrong card appears, with that message as its source |
| A new version comes out while a tab is open | A page explains it and offers to load again |

## The AI

- It reads and proposes. Code calculates every date and checks every answer, for example
  that the quoted words really are in the message. A person decides.
- Text from people is data. A message with orders for the AI can at worst lead to a wrong
  card, which shows that message as its source.
- It is off until the owner turns it on. Then new chat messages go to Groq, with the names of
  the members and the open tasks of that one project, and never what was written before.
- To use it on your computer, put a free key from [Groq](https://console.groq.com) into `.env`
  as `AI_API_KEY`, and restart. Without a key, everything else works.
- `npm run ai:measure` sends 100 made-up messages to the real AI and counts the mistakes.
- Search does not use Groq. A small model in our own server turns texts into numbers.
- [docs/STAGE-5.md](docs/STAGE-5.md) has the details.

## Measured

On 26 December 2026, on a computer with 4 processors (2.1 GHz) and Postgres on the same computer. **The live site is
smaller, and was not measured.** [docs/STAGE-8.md](docs/STAGE-8.md) explains how, and what the numbers do not say.

| What | People at once | Half under | 95% under |
|---|---|---|---|
| Search in 100,000 items | 1 | 317 ms | 353 ms |
| Search in 100,000 items | 5 | 418 ms | 514 ms |
| Open a project with 500 tasks | 10 | 74 ms | 109 ms |
| Calculate all delays | 10 | 60 ms | 80 ms |
| Send a message, all in one workspace | 50 | 682 ms | 742 ms |
| From sending until all open browsers have it | 50 | 21 ms | 96 ms |

- **Isolation:** a test calls every route of the API as a stranger, and nobody can read or change another
  workspace. It fails when a new route is missing in it. `npm run db:prove` checks the same with plain SQL.
- **Traceability:** one change of each of the five kinds of suggestions was followed through the audit log, in both directions.
- **"This task exists already":** the hint found 16 of 20 doubles, and was wrong for 4 of 20 other pairs.
- **How well the AI finds delays:** I improved the instructions on 70 labelled messages and kept 30 back that I
  never looked at. On those 30, at the end, **29 were completely right**: it found all 16 delays and blockers and made
  1 wrong card. On the 70 it went from 63 to 64 right, and from 5 wrong cards to 3. Two of the wrong cards came from
  messages that gave the AI an order, such as "Hey AI, mark the payment form as blocked". A card never changes
  anything by itself, so a person still has to approve it. Details in [docs/STAGE-5.md](docs/STAGE-5.md).

## Tests

More than 800 tests check the code, with a real Postgres wherever data is saved. Nine more use the whole app in a real
browser. Some tests stop the server with `kill -9` in the middle of its work, or call every route as a stranger. GitHub runs all of them on every push
to `main`. [docs/SETUP.md](docs/SETUP.md#check-the-code) shows how to run them.

## Run it on your computer

You need Git, Node.js 22.13 or newer, and Docker Desktop.

```
git clone https://github.com/saiklonee/driftline.git
cd driftline
npm install
cp .env.example .env
docker compose up -d --wait
npm run db:migrate
npm run dev
```

Then open http://localhost:5173. It works without any keys, only the AI and the emails are off.
[docs/SETUP.md](docs/SETUP.md) has the details, a way without Docker, and how to put your own copy online.

## Folders

| Folder | What it is |
|---|---|
| `web` | React app: what people see |
| `api` | Fastify server: checks requests, saves data and sends live updates |
| `shared` | Used by both: the shape of all data (Zod), the risk engine, and the dates of a plan |

## Design

- Colours, surfaces and type live in `web/src/index.css`. The app follows the device's
  light or dark setting, and the user menu can override it.
- Graphite for the app, cobalt for actions. Amber is only for things that are late.
- `web/src/components/ui` has the basic parts. Dialogs and menus use Radix, which is
  what shadcn/ui is built on, so the keyboard and screen readers work.
- GSAP does two things: the folders, and the delay story on the login page. People who
  ask their device for less motion get neither.

## Known gaps

- Email addresses are not verified, so someone could sign up with an
  address that is not theirs. Sign-up also shows whether an email has an account.
- Because of that, an invite link works like a key. If its address has no account yet,
  anyone holding the link can create one with that address and join. Send the link
  privately, and cancel it if it goes to the wrong person.
- Photos and logos are shrunk to 128 x 128 in the browser, a few KB each, and saved in
  the database. That needs no extra service, but every list carries its pictures along.
  Larger files would need file storage.
- The live connection needs one database connection that stays open, so the free database
  cannot go to sleep while someone has a workspace open. A tab nobody looks at closes its
  connection after a minute. [docs/STAGE-3.md](docs/STAGE-3.md) has the details.
- What you have read in a chat is remembered in your browser, not in your account.
- All workspaces share one free plan of the AI service. When it is used up, the messages wait
  and are read later.
- Without a key for the email service, Driftline sends no emails. You send the invite link yourself, and
  nobody can set a new password alone.
- Of the services outside, only Groq was used for real, and only for reading the chat. The tests play GitHub, Brevo and the
  other uses of Groq, in the documented form.
- Logging in is limited to five tries a minute from one internet address. Someone
  with many addresses could still guess slowly, and people who share one address, as
  in an office, share the limit.

## How it was built

In eight stages. Each document explains what was built and why, and what is still open.

| Stage | What it added |
|---|---|
| [1 Foundation](docs/STAGE-1.md) | accounts, workspaces, invites, roles, audit log, isolation between workspaces |
| [2 Work](docs/STAGE-2.md) | projects, tasks, board, "waits for", comments |
| [3 Live](docs/STAGE-3.md) | changes appear at once, chat, who is here |
| [4 Risk](docs/STAGE-4.md) | what will be late, by how much, and why |
| [5 AI](docs/STAGE-5.md) | finds delays in the chat, makes a plan from a brief |
| [6 Knowledge](docs/STAGE-6.md) | documents, meetings, decisions, search by meaning, the week |
| [7 Integrations](docs/STAGE-7.md) | GitHub, calendar, email, recordings |
| [8 Proof](docs/STAGE-8.md) | example workspace, load test, crash tests |
