## Hi, I'm Siddharth

AI engineer in Berlin. I build LLM systems you can check: every answer points to its source, every model call is costed, and every slow request can be traced.

Six months as an AI engineer (working student) at Firmway, now doing an MSc in Data Science.

**[Portfolio](https://siddharthahir.dev)** · **[LinkedIn](https://www.linkedin.com/in/siddharth-ahir-798754262/)** · **[Email](mailto:sidahir25820@gmail.com)**

---

### Projects

| | What it is | Proof |
|---|---|---|
| **[Madhav](https://github.com/sidddharthhahir/madhav)** · [live](https://madhav-beta.vercel.app/) | Citation-grounded RAG over the Bhagavad Gita. Hybrid retrieval (BM25 + embeddings); every cited verse is checked against the source text before the answer is shown, and an answer that fails is retried or withheld. Python, FastAPI, Claude. | 701 verses in 4 languages · 106 evaluation questions · 9/9 fake citations caught in tests · CI on every push |
| **[Pulse](https://github.com/sidddharthhahir/Pulse)** · [live](https://pulse-demo-woad.vercel.app/) | Five-step AI workflow for LinkedIn posts: research, rank, draft, edit, tone. Nothing publishes without my approval. Prompt caching and per-run cost tracking. Next.js, TypeScript, Claude API. | 10 real runs · 11 posts published · about $0.57 per run |
| **[MovieWise XAI](https://github.com/sidddharthhahir/MovieWise-XAI)** · [live](https://moviewise-demo.onrender.com/) | Master's thesis: a movie recommender that explains every pick in plain language, from the same evidence that ranked it. LightFM and TF-IDF, SHAP- and LIME-style factors, Llama 3.2 running locally via Ollama. Django. | Thesis graded 1.3 · ~15,000 movies · tested recommender |
| **[Portfolio](https://github.com/sidddharthhahir/portfolio)** · [live](https://siddharthahir.dev) | Hand-written HTML, CSS and JavaScript, English and German, with an assistant that answers from my CV and projects. | Regression tests · 0 accessibility violations |

I also built and run **[WortSteg](https://wortsteg.com)**, a German vocabulary app for people new to Germany (Next.js, React, SQLite).

---

### Experience

**AI Engineer, working student · Firmway GmbH** · Mar 2026 – Sep 2026 · Remote, with on-site weeks in Frankfurt

- Built an AI cost-tracking dashboard (spend by model and provider) and caught a pricing bug before deployment that would have undercounted costs by a third when a new model launched.
- Made search providers swappable (Exa, Bright Data), turning a vendor change from a code rewrite into a one-line config change.
- Set up OpenTelemetry tracing across 8 microservices and found the one API call behind 88% of a slow request's execution time.
- Moved hard-coded prompts into Langfuse, so prompts can be versioned and changed without a deploy.
- Found that 26% of company domains from one data source were invalid and added an AI validation step and a blocklist.
- Integrated PostHog into the customer app to track real usage.

---

### How I work

- **Trace before I tune.** Measure where the time and money go before optimising anything.
- **Make it swappable.** Models and vendors change; switching should be config, not a rewrite.
- **No source, no ship.** If a claim can't be checked against its source, it doesn't reach the user.
- **AI drafts, a human decides.** Anything public or risky waits for a person to say yes.

---

### Skills

- **AI & LLM:** LLM integration, RAG, hybrid retrieval, prompt engineering, AI workflows, evaluation
- **Observability:** OpenTelemetry, Langfuse, distributed tracing, PostHog
- **Backend:** Python, FastAPI, Django, Java, Node.js, REST APIs, Docker
- **Frontend:** React, Next.js, TypeScript, Tailwind CSS
- **Data:** PostgreSQL, SQLite, MySQL

### Education

- **MSc Data Science** · Arden University, Berlin · May 2026 – present
- **MSc Computer Science (not completed)** · IU International University of Applied Sciences · Sep 2023 – Apr 2026 · thesis graded 1.3
- **Bachelor of Computer Applications** · Gujarat University, India · Jul 2019 – Apr 2022

**Languages:** English (professional working language) · German (A2, working towards B2) · Hindi, Malayalam (native)
