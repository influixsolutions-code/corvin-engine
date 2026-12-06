# Corvin Engine

**A system that finds what works on TikTok, writes new carousels with AI, designs them automatically and gets them
ready to post on 16 accounts, in Romanian and French.**

I built it to run my own digital-book business. I'm not a classic programmer: I designed the system and its rules,
and wrote the code together with AI coding agents (Claude Code).

> The code is private because the system is still in use. This page shows what it does and what it achieved.

https://github.com/user-attachments/assets/dbd6c7ab-ebe0-4e91-ad0a-baebefdcf47a

## Results

Numbers read from the public TikTok profiles on 6 December 2026, for the 16 active accounts.

| | |
| --- | --- |
| **325,000+** followers | all accounts started from zero in autumn 2026 |
| **75 million+** views | |
| **2.6 million** views | on the most viewed carousel; at least 8 carousels passed 1 million |
| **$3,000+** in sales | in the first two months, from the link in each account's bio |
| **1,840+** carousels generated | 578 of them fully written by AI |
| **687** drafts in 6 days | prepared by the phone robot, then posted by hand |

<p align="center"><img src="docs/followers.jpg" width="820" alt="Followers on the 16 accounts"></p>

## How it works

A carousel is a TikTok post made of several images you swipe through. Making one by hand means research, writing,
translating, designing and uploading, again for every account. Corvin Engine turns that into a production line.

**1. Data.** The system collects carousels that already went viral (over 150,000 views in the last year) and reads
their text on the computer with OCR (software that turns the text in an image into normal text). 790 viral posts
were analyzed this way: structure, hook length, views.

**2. AI.** Claude (Anthropic's AI) writes by my rules: the hook (the first slide that stops the scroll), the call to
action, a unique caption for every post, and completely new carousels. One AI agent writes, another one checks the
work against the rules.

<p align="center"><img src="docs/ai.jpg" width="820" alt="The rules file, the writer agent and the critic agent"></p>

**3. Human.** I approve and correct the texts in Excel. When I keep making the same correction, it becomes a written
rule that the AI reads next time. Example: after 61 corrected hooks, the rule became "6 to 10 words, never under 5".

<p align="center"><img src="docs/excel.jpg" width="820" alt="Approving and correcting hooks in Excel"></p>

**4. Design.** The code draws a whole carousel in about one second: red monochrome photos, white text boxes with the
key words in red, an emoji that matches the topic, and the book at the end.

<p align="center"><img src="docs/design.jpg" width="820" alt="A carousel drawn in under a second"></p>

**5. Robot.** Two Android phones connected to the computer. For every post the robot switches to the right account,
picks the photos, adds the sound, writes the caption and saves it as a **draft**. A person opens the draft and taps
Post. About 45 to 55 seconds per carousel per phone.

<p align="center"><img src="docs/robot.jpg" width="820" alt="The two phones preparing drafts"></p>

**Corvin the Monk**, the author of the books and the face of the accounts, is a character created with AI: the face
is generated, and the book texts are written with AI and edited by me.

<p align="center"><img src="docs/corvin.jpg" width="820" alt="Corvin the Monk, a character created with AI"></p>

## Who does what

| The code (automatic) | The AI (Claude) | Me |
| --- | --- | --- |
| collecting viral posts, OCR, design, the queue per account, the phone robot, the Excel tracking | translating, rewriting hooks, captions, brand new carousels, checking the work against the rules | the rules, approving in Excel, posting, the products and the accounts |

## What I learned

- **Reach drops after a viral peak.** Accounts that went viral often got only a few thousand views per post afterwards.
- **I stopped automatic posting.** I tested it for two days, but TikTok's rules don't allow automated publishing, so
  the robot only prepares drafts and a person posts them.
- **Many accounts and cheap products is a fragile model.** That's why the next step is to use the same engine for one
  brand at a time: the brand gives its rules and examples, the AI writes in its languages, the design follows its
  identity, and its team approves and posts.

<p align="center"><img src="docs/results.jpg" width="820" alt="Results"></p>

## Tech, briefly

- **Python** for everything: the image design (Pillow), Excel (openpyxl) and the book PDFs (ReportLab)
- **Claude Code** for the writing, with a writer agent and a critic agent
- **Windows OCR**, running locally, to read text from images
- **adb** (Android's tool for controlling a phone from a computer) for the phone robot
- A small local dashboard that shows the phone screens, the queue and the robot's progress

The video on this page was also made with code (HTML animation rendered frame by frame, an ElevenLabs voice and
automatic sound design), with the same pipeline as [Rigmo](https://github.com/influixsolutions-code/rigmo).
