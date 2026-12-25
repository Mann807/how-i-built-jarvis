# How I Built Jarvis

I am Mann, a Computer Engineering diploma student in Ahmedabad. I built a personal AI assistant
called Jarvis and post the progress on Instagram as **@machetech**.

A lot of people asked for the full documentation. This is all of it — start to finish, including
the Google Cloud setup and how the billing actually works.

> **This is a map, not a copy of my code.**
> Everything I did is explained here: the parts, the order, the cloud setup, the billing, and what
> was genuinely hard. What you will not find is my files or my keys. Follow the map and what you
> build will be yours — and you will be able to fix it when it breaks.

**Contents**

1. [What Jarvis actually does](#1-what-jarvis-actually-does)
2. [What it is made of](#2-what-it-is-made-of)
3. [The build order, phase by phase](#3-the-build-order-phase-by-phase)
4. [What I did in Google Cloud](#4-what-i-did-in-google-cloud)
5. [Paying for the API, honestly](#5-paying-for-the-api-honestly)
6. [The parts that were actually hard](#6-the-parts-that-were-actually-hard)
7. [What to learn first, in order](#7-what-to-learn-first-in-order)
8. [Start here: OpenJarvis](#8-start-here-openjarvis)
9. [Then build your own, in five steps](#9-then-build-your-own-in-five-steps)
10. [What I would tell myself a year ago](#10-what-i-would-tell-myself-a-year-ago)
11. [Questions people keep asking](#11-questions-people-keep-asking)
12. [What is not in this guide, and why](#12-what-is-not-in-this-guide-and-why)

---

## 1. What Jarvis actually does

Worth being straight about first, because most "Jarvis" videos online are edited to look like magic.
Mine really does these things:

- I talk to it, it talks back
- Same assistant on my laptop and my phone
- It remembers things about me between conversations
- It writes and runs code
- It builds websites
- It makes 3D models
- It edits my videos
- It reads my email and tells me what matters
- It runs long jobs in the background while I do something else

It is **not** a robot, it is **not** conscious, and it does not run on a secret model. It is a normal
web app that calls an AI model and has a lot of tools wired into it. That sentence is the whole trick.

---

## 2. What it is made of

Five layers. None of them exotic. Anyone reading this can learn all five.

| Layer | What it is | What it does |
|---|---|---|
| **Brain** | A large language model, called over an API | Understands what I said, decides what to do |
| **Backend** | Python, with a web framework | Holds the tools, the memory, the jobs |
| **Frontend** | Plain HTML, CSS and JavaScript | The page I look at and talk to |
| **Voice** | Speech-to-text and text-to-speech services | Lets me talk instead of type |
| **Hosting** | A cloud server, code kept on GitHub | Keeps it online so my phone can reach it |

**Three ideas do most of the work:**

- **Tools.** A chatbot only answers. An assistant gets a list of things it is allowed to *do* — read
  a file, run code, draw an image, search — and it picks the right one. Everything impressive in my
  videos is a tool plus clear instructions, not a smarter model.
- **Jobs.** Making a video or a 3D model takes minutes. So the work runs in the background, reports
  each step, and can be stopped. Without this the page just sits there and people assume it crashed.
- **Memory.** Facts about me are saved, and the relevant ones go along with each message. That is the
  whole difference between a search box and something that feels like it knows you.

---

## 3. The build order, phase by phase

The honest order it happened in — not the order I planned, the order that worked after a few rebuilds.

### Phase 1 — Brain: get a model answering from my own code
One Python file. Send a question to the model's API, print the answer. Nothing else: no page, no
voice, no features.
*Why first:* if this does not work, nothing else can. And it teaches you to read API documentation,
which you will do every day after this.

### Phase 2 — Face: put a web page in front of it
A Python web framework with one route. An HTML page with a text box and a button that sends your
question to that route and shows the answer.
*Why here:* the moment it is a web page instead of a terminal, it works on your phone too. That
changed how I used it completely.

### Phase 3 — Tools: teach it to do things, not just talk
Describe a tool to the model — its name, what it does, what it needs. The model replies saying
"use this tool with these values". Your code runs it and hands the result back. Then the model
writes the final answer.

Start with one tool. Something boring, like the current time. Then a second. Then ten.

**This is the whole project.** Everything else is decoration. The day the model picked my tool by
itself, Jarvis stopped being a chatbot.

### Phase 4 — Memory: make it remember me
Store facts about the user, then send the relevant ones with every message. Start with a plain file.
A database only when a file stops being enough.
*The mistake I made:* sending it *everything* I had ever said. That is slow and expensive. Send only
what is relevant to the current question.

### Phase 5 — Jobs: let slow work run in the background
Video editing, 3D models and big research take minutes. If you make the user wait on the page, the
page times out and everyone assumes it broke.

So: start the work in the background, give the job an ID, report each step, and show those steps
live. Add a stop button and a time limit from the start, not later.

### Phase 6 — Live: put it on the internet
Code goes to GitHub. A cloud host runs it from there. Keys live in the host's environment variables,
never in the code. Open it on your phone — now it is really yours.
*Rule I follow:* if a key would appear in a screenshot, it is in the wrong place.

Voice came after all six, and the 3D, video and website tools came after that. They are all just
more tools hanging off phase 3.

---

## 4. What I did in Google Cloud

This is the part nobody explains properly. Two separate things live here: the **AI model key**, and
**permission to read my own Google data**. They are set up differently.

### Part A — the Gemini API key

1. **Open Google AI Studio** — `aistudio.google.com`, signed in with a normal Google account.
2. **Create an API key** on the API keys page. If you are new, it makes a Google Cloud project for
   you automatically and attaches the key to it.
3. **Understand what you just got:** a free-tier key. No credit card needed. It works immediately,
   with limits.
4. **Put the key somewhere safe** — an environment variable. Not in your code, not in a screenshot,
   not in a video. Treat it exactly like a password.

**About the free tier:** on the free tier, Google may use your prompts and responses to improve its
products, and human reviewers may read them. On the paid tier it does not. So: free tier for learning
and experiments, paid tier for anything with real personal data in it.

**About rate limits:** they are counted **per project, not per key**. Making a second key does not
give you more quota. If you go over, calls come back as HTTP 429 and you wait. Daily limits reset at
midnight US Pacific, which is the middle of the day in India — useful to know when your quota suddenly
returns at a strange hour.

### Part B — letting Jarvis read my own Google data

Separate from the model key. This is OAuth: my app asks Google for permission to read my Gmail, and
Google asks me to approve it.

1. **Open the Google Cloud console**, using the same project the API key is in, so everything stays
   in one place.
2. **Enable the API you need** — Gmail API, Drive API, Calendar API. Only the ones you will really
   use. Each is enabled separately.
3. **Set up the OAuth consent screen** — the screen a user sees when your app asks permission. App
   name, support email, and your app's links.
4. **Choose your scopes carefully.** A scope is one specific permission. I use the read-only Gmail
   scope, so Jarvis can read mail and can never send it. Pick the narrowest scope that does the job.
5. **Add yourself as a test user.** While the app is in Testing status, only accounts on that list
   can authorise it.
6. **Connect once, store the token.** You approve the consent screen, your app receives a refresh
   token, and that token is what keeps it working afterwards.

> **The gotcha that cost me a whole week.**
> While your app's publishing status is **Testing**, a test user's authorisation — and the refresh
> token with it — **expires 7 days after you consent**. Your app does not crash. It quietly stops
> working, days later, and you have no idea why. Testing mode is also capped at 100 test users.
>
> Fix: switch the publishing status to **In production**, then connect once more, because a token
> issued while it was still in Testing keeps its old 7-day clock. If it is only ever going to be you
> using it, look at Personal mode instead — it skips the 7-day expiry and the user cap.

Ask for the smallest permission that works. "Read my email" is a very large thing to hand to a
program you wrote last week. Read-only means a bug can embarrass you, but it cannot send anything
to anyone.

---

## 5. Paying for the API, honestly

You can build everything in this guide without paying anything. You start paying only when you want
more speed, higher limits, or the bigger models.

### Free first

The Gemini API has a real free tier. No credit card, no billing account, no expiry — just rate limits
set per project, which you can see in AI Studio. For learning, for your first fifty experiments, and
for most college projects, the free tier is genuinely enough.

### How the paid tiers work

Turning on billing moves your project up a tier. Higher tiers mean **higher rate limits**, not a
different model.

| Tier | How you get there | What changes |
|---|---|---|
| **Free** | Just an active project | Lowest limits. Your prompts may be used to improve Google's products. |
| **Tier 1** | Set up billing — prepay usually starts at about $5 | Much higher limits. Your data is no longer used for product improvement. |
| **Tier 2** | $100 paid in total | Higher limits again. |
| **Tier 3** | $1,000 paid in total | Serious production limits. Not where a student needs to be. |

Those numbers were right when I wrote this and Google changes them. Always check the official pricing
and rate-limit pages before you decide anything — do not trust a blog post, including this one, for a
current price.

### How you actually pay, from India

1. **Open billing for your project** — from AI Studio or the Google Cloud console. Same project as
   your key.
2. **Add a payment method.** In India you can use a card, and UPI is supported for Google Cloud
   payments. There is also a prepay option, where you add a balance and spend down from it.
3. **Prepay if you are nervous.** Prepay means you add a fixed amount and that is what is there. For
   a student with no safety net, this is the sane choice.
4. **Set a budget alert on day one** — Google Cloud → Billing → Budgets & alerts. Set an amount you
   would be comfortable losing, with alerts at 50%, 90% and 100%.
5. **Check your usage every few days,** especially in the first two weeks when your code still has
   bugs in it.

> **Please read this twice.**
> A budget alert **does not stop the spending**. It sends you an email. That is all it does. If your
> code gets stuck in a loop at 2 a.m. and calls the API ten thousand times, the alert will arrive and
> so will the charges.
>
> Protect yourself in your own code instead: a hard limit on calls per minute, a timeout on every
> job, and a stop button. I learned this the normal way, which is to say the expensive way.

**What costs money:** every call to a paid model, charged on how much text goes in and comes out.
Voice services charge per character or per minute. Image and video generation cost noticeably more
per use than text.

**What costs nothing:** your own code, your own server's work, anything you draw or calculate
yourself, and local models through Ollama. This is why I do as much as I can in plain Python instead
of asking the model.

**How to spend less:** use a small fast model for small jobs and the big one only when it matters.
Send less context. Cache what repeats. Do not call the model for something a simple `if` statement
can decide.

---

## 6. The parts that were actually hard

If you only read one section, read this one. Nobody puts this in a tutorial, and it is where all the
time goes.

- **Making tools reliable.** Getting a tool to work once is an afternoon. Getting it to work every
  time, with bad input, no internet, and a half-finished file, is a week. This is most of the job.
- **Long jobs on a small server.** Video and 3D work eat memory. A cheap server runs out and kills
  the process with no error you can read. I had to split work into pieces and cap everything.
- **The model not following instructions.** You write a clear rule and it ignores it anyway. Fixing
  this is rewriting the instruction, giving examples, and checking the output in code instead of hoping.
- **Tokens expiring silently.** The Google 7-day thing in section 4. Nothing breaks loudly. It just
  stops, days later, while you are looking somewhere else.
- **Phone versus laptop.** What looks right on a laptop is unusable on a phone. I rebuilt the whole
  interface for small screens, and I use it on my phone more than anywhere else.
- **Knowing when to stop.** There is always one more feature. At some point you have to use the thing
  instead of building it. I am still bad at this.

---

## 7. What to learn first, in order

Do not skip to the end. I did, and I wasted months.

1. **Python basics** — variables, functions, loops, dictionaries, reading and writing files.
2. **What an API is** — a request goes out, a response comes back, usually JSON. Learn to read
   documentation. This single skill unlocks everything else.
3. **A Python web framework** — FastAPI or Flask. Make a route that takes something in and sends
   something back.
4. **HTML, CSS and a little JavaScript** — enough for a page with a text box and a button that calls
   your backend.
5. **Calling an AI model from your own code** — read the official docs of whichever model you use.
   Plain text in, plain text out.
6. **Tool calling** — the real jump from chatbot to assistant. Spend proper time here.
7. **Deploying** — getting it off your laptop so your phone can open it. Also: environment variables.
8. **Voice** — last. It is the easiest part and the least important one, even though it looks the
   most impressive in a reel.

If you are at step 1, you are not behind. I started there too, and not very long ago.

---

## 8. Start here: OpenJarvis

If you want something working **today**, do not start by writing an assistant from nothing. Start
with an open-source one, use it, break it, read its code, then write your own.

**OpenJarvis** is a free, open-source framework for personal AI that runs locally on your own machine.
It came out of research work at Stanford, it is properly maintained, and it is the closest free thing
to what I built.

- Repository: **https://github.com/open-jarvis/OpenJarvis**
- Documentation: **https://open-jarvis.github.io/OpenJarvis/**

### Install

macOS, Linux, or Windows with WSL2:

```bash
curl -fsSL https://open-jarvis.github.io/OpenJarvis/install.sh | bash
```

Native Windows, in PowerShell:

```powershell
irm https://open-jarvis.github.io/OpenJarvis/install.ps1 | iex
```

> **One safety note, because nobody tells beginners this.**
> A command that downloads a script and runs it straight away is trusting whoever wrote that script
> completely. Open the URL in your browser and read the file before you run it. Do that for every
> install command you find online, including the ones in this guide.

### Or install by hand, to see every step

```bash
git clone https://github.com/open-jarvis/OpenJarvis.git
cd OpenJarvis
uv sync
uv run jarvis init
```

### Run it

```bash
jarvis
```

`jarvis doctor` tells you what is still downloading or missing.

### Pick a starter setup

```bash
jarvis init --preset code-assistant
```

Presets: `chat-simple`, `code-assistant`, `deep-research`, `scheduled-monitor`, `morning-digest-mac`,
`morning-digest-linux`, `morning-digest-minimal`.

Start with `chat-simple` to see it work, then `code-assistant` to watch an agent use tools — that is
phase 3 from section 3, running in front of you.

### Run the model on your own machine, for free

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama serve &
ollama pull qwen3:8b
```

This matters more than it sounds. A local model costs nothing per message, so you can experiment for
hours without watching a bill. Learn on a local model and move to a paid API later, only if you need
the quality.

---

## 9. Then build your own, in five steps

Each step must work before you start the next. No exceptions — this is the rule I broke most often
and paid for every time.

1. **Talk to a model from your own code.** One Python file. You type a question, it prints the answer.
   Do not add anything else until this works.
2. **Put a page in front of it.** A web framework, one route, one HTML page with a text box and a
   button. Now it is an app.
3. **Give it one tool.** One. The time, a file, the weather. Teach the model the tool exists and let
   it choose. When it picks the tool by itself the first time, that is the moment the whole thing clicks.
4. **Give it memory.** Save facts about the user and send the relevant ones with each message.
5. **Put it online.** Push to GitHub, deploy to any cloud host, open it on your phone. Keys in
   environment variables so they never sit inside your code.

After five steps you have a real assistant. Everything after that is just adding more tools.

---

## 10. What I would tell myself a year ago

- **The model is the easy part.** The tools are the work.
- **One thing that works beats ten that half work.** I rewrote Jarvis many times because I stacked
  features onto a shaky base.
- **Long jobs need a progress line,** a stop button and a time limit.
- **Keys out of your code on day one,** not "later". "Later" is how people leak keys on GitHub.
- **Errors are information.** Read the whole message; the answer is usually in the last line. Pasting
  it into an AI and reading the explanation is a perfectly good way to learn.
- **Set the spending limit first,** before the first paid call, not after the first scary bill.

---

## 11. Questions people keep asking

**Will you give me your code?**
No. Two reasons, both honest. It has my personal data and my keys all through it. And copying it
would not teach you anything — you would have a thing you cannot fix when it breaks. Everything you
need to build your own is in this guide.

**Which model do you use?**
A paid cloud model, because I need the quality for voice and long tasks. You do not need to start
there. Start free, either on the free API tier or with a local model through Ollama.

**How much does it cost to run?**
That depends entirely on how much you use it and which model you pick, so any number I give you would
be wrong for you. What matters is the method in section 5: start free, prepay a small amount, set a
budget alert, and put a hard call limit in your own code.

**What laptop do I need?**
Any laptop can do phases 1 to 3. For running models locally, more RAM helps most.

**How long did it take?**
Months, and it is not finished. The version in my early reels and the version now are very different
programs.

**Do I need Google Cloud specifically?**
No. I used Gemini, so my setup is Google's. Other providers have their own key pages and billing. The
shape is the same everywhere: get a key, keep it secret, watch what you spend.

**Can I use this to make money?**
Eventually, yes. Not on day one, and not by copying someone's repo.

**I am stuck. Will you help?**
Comment on the post or send a DM. I read them. I cannot write your code for you, but I will point you
in the right direction.

---

## 12. What is not in this guide, and why

So nobody gets to the end and feels tricked:

- **My source code** — personal data and keys are mixed through it. Publishing it would be a privacy
  problem for me and a learning problem for you.
- **My keys and account details** — nobody should ever publish those. If you see someone sharing an
  API key in a video, they have made a mistake.
- **What I personally spend** — my numbers would tell you nothing useful about yours. The method in
  section 5 is the part that transfers.
- **My exact hosting setup** — publishing precisely how a live server is configured is a security
  risk. The approach is in phase 6; the configuration stays mine.
- **The business side** — what I do with Jarvis for work is my own, not a tutorial.

Everything that actually matters for *you* building *yours* is in sections 1 to 10. I have not held
back any step that you need.

---

## Follow the build

- Instagram: **@machetech**
- The "Building Jarvis" series is on YouTube as well.

If you build something from this, tag me. I would genuinely like to see it.
