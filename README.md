<!-- PROJECT SHIELDS -->
[![Status][status-shield]][status-url]
[![Python][python-shield]][python-url]
[![LinkedIn][linkedin-shield]][linkedin-url]

<!-- PROJECT HEADER -->
<br />
<p align="center">
  <h3 align="center">Mehjo</h3>

  <p align="center">
    A personal AI briefing service. It processed around 4,000 articles a day,
    linked them in a knowledge graph and sent each reader a daily briefing.
    <br />
    <a href="#about-the-project"><strong>Read the case study »</strong></a>
  </p>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top" width="50%">
      <img src="images/briefing.png" alt="A daily briefing delivered in Telegram, 2 May 2026" width="320"><br>
      <sub>A morning briefing, May 2026</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <img src="images/search.png" alt="Searching the knowledge base and saving a note in Telegram, March 2026" width="320"><br>
      <sub>Searching the archive and saving a note, from the March 2026 prototype</sub>
    </td>
  </tr>
</table>
<p align="center"><sub>Both shown under the earlier "Eight" branding.</sub></p>

<!-- TABLE OF CONTENTS -->
<details open="open">
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#how-it-works">How It Works</a></li>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li><a href="#results">Results</a></li>
    <li><a href="#design-decisions">Design Decisions</a></li>
    <li><a href="#timeline">Timeline</a></li>
    <li><a href="#why-i-shut-it-down">Why I Shut It Down</a></li>
    <li><a href="#lessons">Lessons</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## About The Project

I follow AI and robotics, emerging markets, commodities, geopolitics and UK
investment, and wanted a short daily briefing that explained why each story
mattered and how the stories related to each other.

Mehjo read 117 news and research feeds, extracted the companies, people,
countries and commodities from each article, and stored them in a knowledge
graph. Every morning it sent each subscriber a personal briefing on Telegram
and by email. Readers could ask how two things were connected (`/connect A B`),
search the archive, save notes and ask questions in plain language. Their
feedback updated their profile overnight.

> **Status:** 🗄️ Closed as a product. The code is private and this repo is the
> case study. I'm reworking it as a personal research tool.

### How It Works

<p align="center">
  <img src="images/pipeline.png" alt="Mehjo pipeline: feeds are ingested every 3 hours into a Postgres knowledge graph linked to Wikidata; each morning articles are scored per reader, written into a briefing and delivered, with feedback updating profiles nightly" width="100%">
</p>

1. **Ingest.** Every 3 hours the pipeline fetched each feed, skipped URLs it had
   already seen and downloaded the article text. The fetcher refused private
   network addresses because feed links come from outside sources.
2. **Extract.** A small, fast model read each article in batch jobs and returned
   entities and relationships in a fixed schema, so the output always parsed.
3. **Link.** Entities were matched to 5,000+ Wikidata records. Duplicates such as
   "OpenAI" and "OpenAI LLC" were then merged in five passes, the last using
   embedding similarity. The first run merged 388. Merges were soft, so each one
   could be traced.
4. **Score.** Articles were ranked against each reader's profile embedding,
   weighted by source type and adjusted for their interests and saved notes.
5. **Write.** A larger model wrote the briefing. Each item had to name an entity,
   quote a number from the source and state a consequence, or it was dropped.
   Article text was handled as untrusted input to guard against prompt
   injection.
6. **Learn.** Each night the model suggested changes to a reader's profile based
   on what they had engaged with. A change was only applied if it was small and
   the model was confident in it.

### Built With

* [Python](https://www.python.org/) + [FastAPI](https://fastapi.tiangolo.com/) — the service
* [PostgreSQL](https://www.postgresql.org/) + [Alembic](https://alembic.sqlalchemy.org/) — articles, knowledge graph, users
* LLM APIs with batch processing and prompt caching — extraction, writing, profiling
* [sentence-transformers](https://www.sbert.net/) — embeddings for scoring and entity matching
* [Wikidata](https://www.wikidata.org/) — canonical entities
* [python-telegram-bot](https://python-telegram-bot.org/), [Resend](https://resend.com/), [Stripe](https://stripe.com/) — delivery and payments
* Docker, Caddy, GitHub Actions, Sentry — deployment and monitoring

<!-- RESULTS -->
## Results

| | |
|---|---|
| Throughput | ~4,000 articles a day from 117 feeds, with no manual intervention |
| Knowledge graph | 5,000+ Wikidata-linked entities, with duplicates merged automatically |
| Reader features | Daily briefing, `/connect`, archive search, notes, free-text questions, feedback |
| Payments | Stripe subscriptions with onboarding and cancellation |
| Testing | ~730 automated tests run in CI before every deploy |
| Time to build | About three weeks from first commit to production |

Running costs were higher than they needed to be; see [Lessons](#lessons).

<!-- DESIGN DECISIONS -->
## Design Decisions

- I planned to use Neo4j for the graph, but the VPS didn't have enough memory to
  run it alongside the app, Postgres and the embedding model. I stored the graph
  in Postgres tables instead and wrote path-finding as a breadth-first search
  with one query per layer. That kept it to a single database and let the tests
  run on SQLite.
- Extraction started in real time and later moved to batch jobs with prompt
  caching. A briefing sent once a morning didn't need real-time processing, and
  batch pricing is lower.
- Every model call was logged, and an admin command showed daily and monthly
  spend for each service.
- A feed checker tested 167 sources and removed 49 that were blocked or no
  longer published, recording the reason for each.
- CI ran linting, type checks and tests, then deployed automatically. Payment
  webhooks were idempotent, and the app wouldn't start in production with
  default secrets.

<!-- TIMELINE -->
## Timeline

| When | What |
|---|---|
| Late Mar 2026 | Prototype: an agent workflow (OpenClaw + n8n) writing me a daily briefing from keyword-filtered feeds |
| 13 Apr | Rebuilt as a service; ingestion, briefing and Telegram delivery working on day one |
| 15–30 Apr | Payments, onboarding, knowledge graph, `/connect`, chat, email, profile learning, monitoring |
| 1 May | Batch-only ingestion with prompt caching |
| Later in 2026 | Closed as a product |

<!-- WHY I SHUT IT DOWN -->
## Why I Shut It Down

The system worked, but it wasn't a viable business. Selling a daily briefing
depends mostly on sales and distribution, and that wasn't where I wanted to
spend my evenings. A few months later I found an MCP server that covers similar
ground, which confirmed the decision. I still use Mehjo myself and am reworking
it as a personal research tool.

<!-- LESSONS -->
## Lessons

What I'd do differently:
- I built everything on one provider's models without comparing alternatives.
  Routing bulk work to cheaper models, for example through OpenRouter, would
  have cut the running cost considerably.
- Several steps that used model calls could have been ordinary code, which is
  cheaper and more predictable.

What carried over:
- Schemas and fixed editorial rules improved output quality more than changes
  to the prompts did.
- Linking and merging entities took more work than the model calls, and it's
  what made `/connect` reliable.
- Usage stats, logs, health checks and feed validation made the system
  manageable to run alongside a full-time job.

<!-- ROADMAP -->
## Roadmap

Reworking Mehjo as a personal research tool:

- [ ] Move bulk extraction to cheaper models
- [ ] Replace LLM steps with deterministic code where judgement isn't needed

<!-- CONTACT -->
## Contact

Philori — [LinkedIn](https://linkedin.com/in/philori)

<!-- MARKDOWN LINKS & IMAGES -->
[status-shield]: https://img.shields.io/badge/status-closed%20as%20product-lightgrey.svg?style=for-the-badge
[status-url]: #about-the-project
[python-shield]: https://img.shields.io/badge/python-3.12-blue.svg?style=for-the-badge&logo=python&logoColor=white
[python-url]: https://www.python.org/
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://linkedin.com/in/philori
