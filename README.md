# Choi Sangyoung 최상영

**Founder & CEO, GL Semiconductor / SL Semiconductor** · **AI consultant (Seoul)**

36 years in semiconductors — IC design and layout at Samsung, then enterprise sales at Fairchild,
Philips and Seoul Semiconductor, and since 2010 running my own distribution and solution business.

Now I build small, working tools that take repetitive business admin off a manager's desk, and I
teach teams how to do the same with AI.

English · 한국어 (all product UIs are Korean)

---

## Live web tools

Already deployed and open to anyone — click and use, no sign-up, no key.

| Tool | What it does | Open |
|---|---|---|
| **Bid Scout** — public-procurement collector | Pulls Korean Nara Jangteo notices (construction / services / goods) over a 10–90 day window, keeps the ones matching your keywords, and lists the attached tender documents so they open straight from the list | [5-sangsangwuri-bid.vercel.app](https://5-sangsangwuri-bid.vercel.app) |
| **CS Diagnostic & Response** | Knowledge-base CS assistant with three response tones, unresolved-ticket tracking, and a scored six-part diagnosis that ends in a written report | [2-customer-service-system-diagnosis.vercel.app](https://2-customer-service-system-diagnosis.vercel.app) |
| **Company landing page** | The one-page version of this profile: semiconductors → AI adoption | [0-sy-landingpage-n14y.vercel.app](https://0-sy-landingpage-n14y.vercel.app) |
| **Travel agency expense diagnosis** | Reads a travel agency's cost-settlement structure and shows where the margin leaks, item by item | [1-travel-company-expance-diagnosis.vercel.app](https://1-travel-company-expance-diagnosis.vercel.app) |
| **Marketing channel setup** | Per-channel execution guide — what to post, in which format, on which channel | [3-marketing-channel-setup.vercel.app](https://3-marketing-channel-setup.vercel.app) |
| **Digital & AI marketing 20** | The 20 plays behind my column series, as a browsable handbook | [5-blog-marketing-bible.vercel.app](https://5-blog-marketing-bible.vercel.app) |

## Production sets — finished packages, opened offline

Each set below is complete and ready to run, not a sketch or a demo stub. Every one ships the same
five parts:

**① working program · ② standard prompts · ③ user guide · ④ technical spec · ⑤ masked sample data**

Download the ZIP, open the HTML in it, and the program runs in the browser — no install, no build
step, no server. Parts ②–④ are what you hand to an AI to rebuild, extend or re-brand the tool for
your own organisation; ⑤ shows the input shape with fictional values.

| Project | What it is | Stack | How to open |
|---|---|---|---|
| [CAD 3D Studio](https://github.com/sangyoungchoi5050-ui/cad-3d-studio) | Turns a 2D drawing (DXF/DWG) or a 3D part (STEP/STL) into a 1080p MP4 — rendered in the browser, nothing uploaded, no render farm | Single HTML · three.js · mp4/webm-muxer | Open `01-pgm/dwg_video_tool_pro_v2.0.html` — a sample drawing sits beside it in `01-pgm/samples/` |
| [Multi-Bot Orchestration](https://github.com/sangyoungchoi5050-ui/multi-bot-orchestration) | An 11-role, three-tier AI bot team — a lead that routes work, a verifier that can block delivery, execution bots below — with an interactive simulator that runs the whole chain locally | Single HTML · role prompts (EN/KO/JSON) · state-machine spec | Open `01-pgm/index.html` and press Run — the simulator needs no API key |
| [Social Economy AX Cases](https://github.com/sangyoungchoi5050-ui/social-economy-ax-cases) | Eight real consulting cases, anonymised A–H, each rebuilt as its own five-part set: SNS studio, care delivery, food manufacturing, bid proposal, contract review, PC audit, public-bid search | One HTML per case · serverless where needed · prompts · specs | Pick a case folder (`01-sns-studio-a` … `08-public-bid-search-h`), open `01-pgm/` inside it; each folder carries its own five parts |

## What I work on

- **Business process automation** — turning monthly document chains (orders, shipping, invoices,
  payment matching) into one flow with explicit rules.
- **AI in the field** — knowledge-base assistants and agents that answer with citations, keep an
  audit trail of unresolved cases, and hand off to a human when the case leaves the script.
- **Documents worth keeping** — a consulting deliverable repeated eight times becomes a five-part
  set that the next organisation can run on its own.
- **Marketing systems** — a repeatable publishing engine across Naver, YouTube, Instagram, Kakao and
  newsletters, with one source turned into six channel outputs.

## Background

| Period | Role |
|---|---|
| 2010 – now | GL & SL Semiconductor — founder, CEO |
| 2005 – 2009 | Seoul Semiconductor — sales director |
| 2002 – 2005 | Philips Semiconductors — Samsung account manager / sales director |
| 1999 – 2002 | Fairchild Semiconductor — sales |
| 1991 – 1999 | Samsung Semiconductor — analog/IC design engineer → marketing manager |

Kwangwoon University (Electronics, 1991) · Korea University MBA (Marketing, 2006)

## Contact

- X: [@xzi1h](https://x.com/xzi1h)
- Each repository README documents the architecture, the prompts and the part list, and links to a
  live demo where the project is deployed.
- Korean UI, English docs — I write both.
