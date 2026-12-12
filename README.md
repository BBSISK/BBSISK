### Hi, I'm Barry 👋

**Engineer turned software developer.** Lean Thinking and Model Based Problem Solving mentality based on 30 years at Intel Ireland experience applied to Software Development. Now I build AI agents and AI-enabled applications, measure whether they work, and ship them to production.

- 🎓 Completing a **Higher Diploma in Software Development** at Maynooth University (2027)
- 📱 **Published on the Apple App Store:** [Taxi of Mum & Dad](https://apps.apple.com/ie/app/taxi-of-mum-dad/id6840149708), my first iPhone app, taken from idea through Apple review to release
- 🆕 **New this month:** [MintedMU](https://mintedmu.onrender.com), a student swap marketplace I lead as Scrum Master in a team of four (React Native, Firebase), and [Yule Love This](https://yule-love-this.onrender.com), pop-up 3D Christmas cards you build in a browser and send on WhatsApp
- 🆕 **New this week:** [Craic the Map](https://craic-the-map.onrender.com), a daily Irish map game with a county league, and an AI agent that watches what my live apps cost on Render and Neon. In its first week it found two leaks 
- 🤖 I build with AI agents every day (Claude Code, Google Antigravity), and I build agents into my own apps
- 🔎 **Ask me anything about my work:** [Ask Barry](https://ask-barry.onrender.com) is my retrieval-augmented generation (RAG) assistant. It answers from my public docs and cites its sources
- 🧭 **Hiring?** [Paste your job ad](https://ask-barry.onrender.com/evidence), or photograph it on your phone: an AI agent I built maps each requirement to evidence in my project docs, with links, and you can share the result by QR code, WhatsApp or email
- 📊 **Every skill, with proof:** my [capability ladder](https://ask-barry.onrender.com/capability) rates each skill from "listed" to "tested", links each level to the section that proves it, and shows the gaps
- 📇 **Everything in one place:** [my links page](https://ask-barry.onrender.com/connect) (projects, live sites, LinkedIn, GitHub and career history)
- 🏭 **From fab to pipeline:** [how my manufacturing disciplines map onto software delivery](manufacturing-to-software.md), from SPC and change control to CI quality gates and real-time fault detection
- 🔒 I care about privacy by design, testing, and software that holds up in real use
- 💼 Open to AI engineering and forward-deployed engineering roles in Dublin

---

### 📈 Life of an AI engineer: every dot links to proof

[![My skills curve: two climbs, engineering foundations and AI engineering, each skill a dot marked with its evidence tier](assets/skills-curve.png)](https://ask-barry.onrender.com/curve)

*Rebuilt every night from quotes that code checks against my public project docs. Nothing here is a self-rating, and an empty dot is a gap I haven't evidenced yet. [Open the live curve](https://ask-barry.onrender.com/curve) to click any dot through to its proof.*

---

### ⚙️ How I build: from prompt to production in minutes

```mermaid
flowchart LR
    A["💬 Prompt<br/>Claude Code / Antigravity<br/>in VS Code"] --> B["👀 Review &<br/>run tests locally"]
    B --> C["📤 git push<br/>to GitHub"]
    C --> D["✅ GitHub Actions<br/>tests + security checks<br/>on a clean Linux runner"]
    D -- pass --> E["🚀 Render<br/>auto-deploys<br/>Docker container"]
    D -- fail --> F["🛑 Deploy blocked<br/>live site untouched"]
    E --> G["🌐 Live in production"]
```

1. **Describe the change** to an AI coding agent in VS Code. It writes the code and the tests alongside it.
2. **Review it myself.** I read the diff and run the tests locally, because the agent drafts and I remain the engineer.
3. **Push to GitHub.** A CI pipeline spins up a fresh machine and runs the full test suite and security checks.
4. **Deploy only on green.** Render deploys automatically, but only after every check passes. A failing change never reaches users.

**Result:** a reviewed, tested change goes from idea to live in about two minutes, with quality gates at every step. It is the same discipline I applied to production lines at Intel: inspect at every stage, and never ship a defect downstream.

---

### 🛠️ Featured projects

**[Ask Barry](https://ask-barry.onrender.com)** · [code](https://github.com/BBSISK/ask-barry)
A retrieval-augmented generation (RAG) assistant, live in production, that answers questions about my projects using only my public GitHub documentation. It cites the repo, file and section behind every answer, and says so when the docs don't support a claim.
- **Measured, not assumed:** a golden test set with trap questions, section-level retrieval metrics, and an AI judge whose quoted evidence is checked in code. I also compared Azure OpenAI, Claude and Gemini on identical evidence, and re-ran the evaluation on AWS Bedrock.
- **I tested the judge too:** I hand-labelled 55 claims, including planted near-misses with one detail changed, and measured my GPT-4.1-mini judge against a second judge of a different kind, TypeSafe's Jev decision model. They agreed on 54 of 55; Jev cost about a seventh as much and its confidence score flags the few uncertain claims for a person. The labelling also showed that I miss single changed details more often than either judge, which is the reason automated checks exist.
- **Evaluation finds real bugs:** asked about "maps SDKs", the agent called the skill supported because a README mentioned an "evidence map". A prompt rule wasn't enough, since the model also read a "planned" section as finished work, so I moved the rule into code and added a trap question as a regression test.
- **Runs itself:** a nightly GitHub Action re-indexes the docs and fails if retrieval accuracy drops. The Azure resources are managed in Terraform, and a model card documents its limits and an EU AI Act assessment.
- **Usable by other AI assistants:** a hosted MCP server lets Claude and ChatGPT query it directly.
- **An AI agent on top, built twice:** it reads a [job ad](https://ask-barry.onrender.com/evidence), calls Ask Barry over MCP once per requirement and returns an evidence map with links. I built it in Microsoft Agent Framework (live) and rebuilt it in LangGraph with parallel tool calls and a human-review mode. On the same 10 ads both reached 98% accuracy, and LangGraph used about 40% more tool calls. Its guardrails are enforced in code: every "evidenced" row must cite a link the tool actually returned, only the one tool is allowed, runs have a budget, and it never scores or ranks a candidate. Evaluated against a no-agent baseline: no false evidence in either, and 100% vs 92% status accuracy. A skill listed only on this profile is labelled "Listed on profile", not evidenced, because a self-description isn't proof of work.
- **Built for use on the spot:** the evidence page runs the agent as a background job and shows each question it asks; a phone camera can scan a printed job ad (the text is shown for checking before anything runs); results can be shared by QR code, WhatsApp or email through a signed link, with no database.

`Azure AI Search` `Azure OpenAI` `RAG` `Embeddings` `LLM evaluation` `Terraform` `GitHub Actions` `MCP server` `Microsoft Agent Framework` `LangGraph` `AI agents` `LLM-as-judge` `TypeSafe Jev` `Amazon Bedrock`

**[Taxi of Mum & Dad](https://apps.apple.com/ie/app/taxi-of-mum-dad/id6840149708)** · 📱 **Live on the App Store** · [web app](https://taxi-mum-dad-eu.onrender.com) · [code](https://github.com/BBSISK/taxi-mum-dad)

[![Download on the App Store](https://img.shields.io/badge/App_Store-Download-0D96F6?logo=apple&logoColor=white)](https://apps.apple.com/ie/app/taxi-of-mum-dad/id6840149708)

A family app that turns the lift into a game: a parent starts a meter, the app times and measures the trip, and the kids' tab grows with cheeky surcharges ("Backseat driver +3"). Kids pay it off with jobs: a tidy room, a visit to Granny, an outdoor afternoon instead of games. It is designed around real family life: kids have no login (their secret receipt link is their only way in), receipts go by Messages, WhatsApp, AirDrop or QR code, credits come off only when a parent confirms, and the data is EU-hosted and minimal.
- **From idea to the App Store:** approved by Apple in November 2026 and live in Ireland and the UK. The iPhone app is a Capacitor 8 native shell around the live PWA, adding the iOS share sheet, haptics on meter actions and opt-in local notifications when a promised job is due. I handled the whole release myself: App Store Connect metadata, privacy labels, age rating, screenshots and review notes. The Android version is in closed testing on Google Play.
- **Ship only what's finished:** Apple rejects hidden features, so the in-car games sit behind a feature flag that removes their routes and scripts entirely. The store app runs with them off, and a separate "Labs" deployment of the same code runs them on for testing on real drives.
- **In-car games for the whole family (in Labs):** Car Bingo (I-spy from an Irish car window, memorise then hide) and County Collector (spot number plates and fill a passport of the 26 Republic counties). They are hands-free by voice, with tap buttons as a fallback, and no audio or transcripts reach the server.
- **Built to be trusted:** GDPR export and delete for a child or a family, location used only while the meter runs (only total kilometres are saved), 36 pytest tests plus Playwright browser tests with simulated speech.
`Flask` `PostgreSQL` `PWA` `Capacitor` `iOS` `App Store` `Google Play` `Feature flags` `Web Speech API` `Playwright` `GDPR`

**[Craic the Map](https://craic-the-map.onrender.com)** · 🎮 Live daily game · [code](https://github.com/BBSISK/craic-the-map)
A daily Irish map game. You get five places a day, from easy cities to hard historic sites, plus a bonus round. You tap where you think each one is on a satellite map of Ireland, score by distance, and play for your county in a 32-county league.
- **Checked in code:** 100 places over five levels plus 30 bonus places, dealt so that no place comes back within 16 days. `npm test` checks that every place sits inside the boundary of its stated county and that nothing repeats over the next two years. That means new places can't quietly break the game.
- **Honest league tables:** a game only counts for your county if you score over 55%. Counties are ranked on their average over today, the week, the month and three months, and a minimum-players setting keeps counties with very few players out. Demo data is flagged in the database and removed with one query.
- **Small and cheap to run:** a plain Node.js server with a small API and PostgreSQL, and MapLibre GL JS with Sentinel-2 satellite imagery, used under its non-commercial licence. Every place comes with its Irish name, what the name means and a fact.
`Node.js` `PostgreSQL` `MapLibre GL JS` `GeoJSON` `Data validation` `Render`

**[MintedMU](https://mintedmu.onrender.com)** · 👥 Team project, live web demo · [code](https://github.com/BBSISK/CS385_Mobile_App)
A free swap marketplace for Maynooth University students, built for my Mobile Application Development module (theme: "a sustainable environment"). Students list things they no longer need under Clothes, Accessories, Electrical and Books, another student requests an item, and both earn carbon points and an estimated kg CO₂e saved when the hand-over is done. I am Lead and Scrum Master in a team of four, running one-week sprints in Jira.
- **Rules the server enforces:** the swap goes request, accept, meet, both confirm. Each step is a pure, tested TypeScript function, and Firestore security rules enforce the same steps on the server: only the owner can reply, each student confirms only for themselves, and points are recorded once, in the step that completes the swap.
- **Built so the backend can change:** screens never call Firebase directly. They use hooks over one `Backend` interface, with an in-memory version for tests and offline demos, and a contract test checks the rules every backend must follow.
- **Carbon figures with sources:** UK government (DESNZ) material factors, with the clothing factor read live from the Climatiq API through a Firebase Cloud Function, so the API key never reaches the app.
- **Team quality gates:** 203 Jest tests, including a full two-person swap, plus ESLint, Prettier, Husky pre-commit hooks and GitHub Actions CI on every pull request. The web build redeploys to Render on every merge, and a read-only admin dashboard shows campus totals.
`React Native` `Expo` `TypeScript` `Firebase` `Cloud Firestore` `Security rules` `Cloud Functions` `Jest` `GitHub Actions` `Jira (Scrum)` `Team project`

**[Yule Love This](https://yule-love-this.onrender.com)** · 🎄 Live seasonal app · [code](https://github.com/BBSISK/yule-love-this)
Pop-up 3D Christmas cards that you build in a browser and send as a private link on WhatsApp. The sender picks one of five designs and adds words, photos, a letter, a short video or voice note and a music-box tune. The recipient needs no account: the card arrives gift-wrapped, unwraps and pops up in 3D, and they can send a reaction back. Cards can be held until a date, and the sender gets a reminder (WhatsApp through Twilio, or email) on the morning it opens.
- **Private by design:** only the sender has an account. Card links carry 128 bits of randomness and are hidden from search engines, and every card and its photos are deleted after 30 days by a nightly job, with a storage lifecycle rule as a second safety net.
- **Cleans what people upload:** photos are re-encoded on the server with all metadata, including GPS, stripped. Videos are checked, limited to 30 seconds and stripped of location and device data with ffmpeg.
- **Locked down:** a strict Content Security Policy with no inline scripts and no third-party requests (fonts and art are self-hosted), CSRF protection, rate limits, single-use sign-in links, and download-my-data and delete-my-account on the account page. 31 pytest tests cover sign-in, privacy, purge and metadata stripping.
`Flask` `PostgreSQL (Neon)` `Cloudflare R2` `Twilio WhatsApp` `ffmpeg` `CSS 3D` `GDPR` `Render`

**Render & Neon spend watch** · AI ops agent
I have several apps live on Render, with databases on Neon, so I built a scheduled Claude agent to keep an eye on what they cost. It reads my Render services and Neon projects through their official MCP servers and reports what is running, what it costs and what is wasting money. It only reports: every fix is a decision I make and check myself. In its first week it found two real problems:
- **A database that never slept:** In My Time's `/health` route queried the database on every call. Render checks `/health` every 5 seconds and UptimeRobot every 5 minutes, so the Neon database never reached its 5 idle minutes and cost about €17 a month. `/health` no longer touches the database (live on 5 December), which should save about €15 a month. The trade-off is a ½ to 1 second delay on the first request after a quiet spell.
- **A paid service that had been down for a week:** AgentMath's health check had returned 503 since 27 November, most likely because its Neon database had been deleted. I suspended the service, saving about €6 a month, and deleted nothing, so it can come back once it has a new database.
`Claude agents` `MCP` `Render` `Neon` `Cost monitoring (FinOps)` `Health checks`

**[Agent Quest](https://github.com/BBSISK/agent-quest-java)**
An AI game-master agent written in Java on Amazon Bedrock with no agent framework: a hand-written agentic loop on the Converse API with four tools, tested with 24 JUnit tests against a scripted fake model. I benchmarked two models on the same scripted game, judged from the tool log: Claude Haiku 4.5 recorded 9 of 9 required state changes and Amazon Nova 2 Lite recorded 0 of 9, even with an explicit prompt rule. Choosing the model mattered more than the prompt.
- **Now with a memory in the cloud:** a Spring Boot REST API saves every game to MySQL on **Amazon RDS**. Five tables with foreign keys and CHECK constraints (the database itself refuses negative gold), parameterised SQL through JdbcTemplate, and each turn saved in one transaction with its tool calls. Proved live with a restart test: the server was stopped and started, and the game came back from RDS with its gold and its story. 44 tests run on every push against an in-memory database, with no AWS needed. A React front end is next.

`Java` `AWS SDK for Java v2` `Amazon Bedrock` `Spring Boot` `REST API` `Amazon RDS` `MySQL` `JDBC` `JUnit` `GitHub Actions`

**[Wall Inspector](https://github.com/BBSISK/wall_inspector)**
AI-assisted skills-assessment platform for civil engineering, heritage conservation and masonry students. Students identify defects in masonry photographs, classify severity and recommend conservation solutions, graded in real time against expert benchmarks. Every AI proposal is tracked as auto-suggested, assessor-accepted or human-graded.
`Flask` `PostgreSQL` `Docker` `Terraform` `GitHub Actions` `Gemini vision` `Human-in-the-loop AI` `MCP server` `COCO / YOLOv8 export`

**[Degree Drift](https://degree-drift.onrender.com/)** · [code](https://github.com/BBSISK/degree-drift)
An interactive data-journalism dashboard that follows Irish university graduates into the sectors of the economy where they work, 1 to 10 years after graduation. It is built on Central Statistics Office (CSO) data linked to Revenue tax records, by field of study and institution. It shows, for example, that at Year 5 more Business (26.9%) and Arts & Humanities (22.6%) graduates work in Irish tech than ICT graduates (24.4%).
- **Honest with small numbers:** the CSO suppresses small cells to protect privacy, and I leave those out rather than estimate them, so a missing flow means the figure was not published.
- **Built to be fast and checked:** a Python standard-library pipeline reads three CSO tables (HEO08, HEO12, HEO16) once and writes one compact file, so the site never calls the CSO API. A custom D3 Sankey diagram shows the flows, TypeScript runs in strict mode, and GitHub Actions builds and deploys every push.
`React` `TypeScript` `Vite` `D3 (Sankey)` `Tailwind CSS` `Python` `CSO open data` `GitHub Actions`

**[The 7pm "Stove Inversion"](https://stove-inversion.onrender.com/)** · [code](https://github.com/BBSISK/stove-inversion)
An interactive dashboard of live air-quality readings from all 113 EPA Ireland monitoring stations, asking why quiet regional towns such as Ennis, Tralee and Longford see winter fine-particle (PM2.5) spikes far above Dublin's. On the 2 November peak it found Ennis at 198.1 µg/m³ against 9.1 µg/m³ at Phoenix Park in the same hour, about 22 times higher and 13 times the WHO 24-hour guideline. In the data the peaks fall in the evening window of 19:00 to 21:00 UTC, not at commuter rush hours, which points to home heating (turf, briquettes, wood) trapped by cold, still nights, set against Dublin's long-standing smoky-coal ban and gas network. It is a public-health story told with public data.
- **Built to be read:** a custom SVG map of Ireland with all 113 stations, time-series charts against the WHO threshold, and 24-hour averages. A Python scraper pulls the readings from the EPA's public air-quality service, and GitHub Actions deploys the site.
`React` `TypeScript` `Tailwind CSS` `Python` `SVG data visualisation` `EPA open data` `GitHub Actions`

**[Housing Pipeline Ireland](https://github.com/BBSISK/housing-pipeline-ireland)** · in progress
A data pipeline that joins three public Irish sources never designed to fit together: the Property Price Register (810,390 sales), South Dublin planning applications (33,304) and Oireachtas parliamentary questions (5,420, of which 349 went to Housing). Sprint 1 is done: every raw file is landed unchanged with a SHA-256 hash and row count, and a [data profile](https://github.com/BBSISK/housing-pipeline-ireland/blob/main/docs/data-profile.md) documents 15 quality issues, with a dashboard of the findings. Along the way I caught my own flawed metric (a "contains a figure" check that read 349 of 349 and fell to 119 of 349 once boilerplate was stripped). Azure storage is built in Terraform with keyless upload. Next: geocoding, matching permissions to later sales, an MCP server and an evaluated Q&A agent.
`Python` `Azure Blob Storage` `Terraform` `GitHub Actions` `Data quality` `Open data` `Data visualisation`

**[SECOM Semiconductor Pipeline](https://github.com/BBSISK/SECOM_Pipeline)** · in progress
A streaming replay of the public SECOM fab dataset (1,567 runs, 590 sensors) aimed at statistical process control monitoring, on AWS. Sprint 1 is done: the data is profiled, there is a record contract with ten reject reasons, a replay producer with fault injection, and a container shipped to ECR by GitHub OIDC (no stored keys) and blocked on critical vulnerabilities. Next: Kinesis, Lambda and SPC monitoring.
`AWS` `Terraform` `GitHub OIDC` `Docker` `Python` `SPC`

**[In My Time](https://www.inmytime.app)**
WhatsApp-based family-history service built on a privacy-first architecture: a grandparent answers one weekly question at a time and the answers pass to a family member, without the content ever being stored. The older person gives her own consent, the questions never assume a conventional life, and the system never assumes someone has died. The StoryCatcher feature lets relatives record interviews together, with per-interviewee access control, client-side encryption and families keeping recordings in their own Google Drive. German localisation, automated API and browser test suites.
`Flask` `WhatsApp Business API` `Cloudflare R2` `Playwright` `Flask-Babel`

**[AgentMath](https://www.agentmath.app)**
Adaptive maths learning platform for Irish Junior Cycle students (aged 12 to 16), with 3,000+ assessment items, classroom games, teacher dashboards that show where students are stuck, and personalised assignments.
`Flask` `SQLite` `JavaScript`

**[Brief](https://www.my30words.com)**
A weekly journaling app: 30-word snapshots of your life, delivered by WhatsApp and email, building a personal record of change over time.
`Flask` `Twilio` `Google & Microsoft OAuth` `PWA`

---

### 🎓 Studying now: H.Dip. in Software Development, Maynooth University (2026–27)

| Semester 1 (Sept–Dec 2026) | Semester 2 (Jan–May 2027) |
|---|---|
| Structured Programming (Java) | Algorithms & Data Structures 2 |
| Algorithms & Data Structures 1 | Web Information Processing (REST, full stack) |
| Software Testing (JUnit) | Software Project (Scrum team, DevOps) |
| Databases | Work Placement Preparation |
| Mobile Application Development (React) | |
| Computer Systems | |

Year-long: Object-Oriented Programming across multiple languages. I publish coursework code here once each module has been assessed.

---

### 🧰 Toolbox

**Languages:** Java (I write it by hand: HDip coursework, and Agent Quest's agent loop and tools) · SQL · Python · JavaScript · HTML/CSS (Python and web code built with Claude Code: I specify, review, test and deploy every change) · TypeScript and React (Degree Drift dashboard, practice and course work) · D3 · Node.js (Craic the Map server)
**Frameworks:** Flask · Gunicorn · Spring Boot (REST API, JdbcTemplate; learning)
**Mobile:** iOS app published on the App Store (Capacitor 8, Xcode, App Store Connect) · React Native with Expo (MintedMU, team project) · Android (Google Play closed testing) · PWAs (service workers, offline, install prompts)
**Data:** PostgreSQL · Firebase (Firestore, security rules, Cloud Functions) · MySQL (Amazon RDS) · SQLite · data modelling & migrations · vector & hybrid search · open-data pipelines (CSO, Property Price Register, planning data) · data profiling and quality · data visualisation (D3) · maps and geodata (MapLibre GL JS, GeoJSON)
**Cloud & DevOps:** Docker · Terraform · GitHub Actions (CI/CD, GitHub OIDC) · Render · Microsoft Azure (Entra ID) · AWS (Bedrock, RDS, ECR, IAM) · Cloudflare · Cloudinary
**AI:** RAG · Azure OpenAI · Azure AI Search · Amazon Bedrock · LLM evaluation (LLM-as-judge, hand-labelled agreement testing) · AI agents (Microsoft Agent Framework, LangGraph, a hand-written Java agent loop, tool calling, guardrails, agent evaluation, a scheduled cost-watch agent on Render and Neon MCP) · MCP · TypeSafe Jev (Cloudflare Workers AI) · Claude Code · Claude API · Gemini API
**Integrations:** REST APIs · webhooks · Twilio / WhatsApp · OAuth (Google, Microsoft/Azure)

---

### 📫 Get in touch

📧 barry.b.sisk@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/barry-s-50135113/)
