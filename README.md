<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Siddharth Ahir, AI engineer in Berlin. LLM systems you can check: cited, costed, traced." src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://siddharthahir.dev"><b>siddharthahir.dev</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/siddharth-ahir-798754262/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:sidahir25820@gmail.com">Email</a>
</p>

I build LLM systems that show their work: every answer points to its source, every model call is costed, and every slow request can be traced. Below is how each one works, the file to open first, and the decision in each that I'd defend in any code review.

<br>

## Madhav · citations that are checked, not trusted

Ask a life question, get an answer from the Bhagavad Gita, and every verse it cites is verified against the source before you see it.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1c1813','primaryTextColor':'#f3dcb8','primaryBorderColor':'#e0a55a','lineColor':'#c9a273','fontFamily':'ui-monospace, monospace','fontSize':'14px','clusterBkg':'transparent','clusterBorder':'#3a3128','titleColor':'#a8a59f'}}}%%
flowchart TB
  subgraph find [" retrieve "]
    direction LR
    Q([question]) --> R[BM25 + embeddings] --> K[LLM rerank] --> G[Claude drafts with citations]
  end
  subgraph check [" verify "]
    direction LR
    V{every citation in<br/>the retrieved verses?} -- yes --> A([answer + verses])
    V -- no --> RT[retry, up to 2x] --> V
    RT -. still failing .-> W([withheld])
  end
  find --> check
```

**Open first:** [`src/gita/answer/validate.py`](https://github.com/sidddharthhahir/madhav/blob/main/src/gita/answer/validate.py), then [`src/gita/pipeline.py`](https://github.com/sidddharthhahir/madhav/blob/main/src/gita/pipeline.py)

**The decision:** a bad citation fails in two different ways. Either the verse doesn't exist, or it exists but was never retrieved for this question, so the model is quoting from memory. The second looks correct and is the more dangerous one, so it's rejected too.

[Live demo](https://madhav-beta.vercel.app/) · [Repository](https://github.com/sidddharthhahir/madhav) · `Python` `FastAPI` `Claude API` `SQLite`

<br>

## Pulse · five AI steps, one human gate

Researches LinkedIn topics, ranks them, drafts and edits posts in my voice, and publishes nothing I haven't approved.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1c1813','primaryTextColor':'#f3dcb8','primaryBorderColor':'#e0a55a','lineColor':'#c9a273','fontFamily':'ui-monospace, monospace','fontSize':'14px','clusterBkg':'transparent','clusterBorder':'#3a3128','titleColor':'#a8a59f'}}}%%
flowchart TB
  subgraph pick [" choose "]
    direction LR
    S[research] --> RK[rank] --> P{{I pick topics}}
  end
  subgraph make [" write "]
    direction LR
    D[deep research + hooks] --> WR[write] --> E[edit] --> AP{{I approve}} --> PB([publish])
  end
  pick --> make
```

**Open first:** [`dashboard/lib/claude.ts`](https://github.com/sidddharthhahir/Pulse/blob/main/dashboard/lib/claude.ts)

**The decision:** every model call goes through one wrapper that keeps cost visible. Extraction steps run with extended thinking switched off, prompts are split into a cached static part and an uncached per-topic part so the cache hits across topics, and usage is recorded for every run.

[Live demo](https://pulse-demo-woad.vercel.app/) · [Repository](https://github.com/sidddharthhahir/Pulse) · `Next.js` `TypeScript` `Claude API`

<br>

## MovieWise XAI · a recommender that has to justify itself

My master's thesis (graded 1.3). Every recommendation comes with a plain-language reason, written by a local LLM from the same evidence that ranked the film.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1c1813','primaryTextColor':'#f3dcb8','primaryBorderColor':'#e0a55a','lineColor':'#c9a273','fontFamily':'ui-monospace, monospace','fontSize':'14px','clusterBkg':'transparent','clusterBorder':'#3a3128','titleColor':'#a8a59f'}}}%%
flowchart LR
  U([your ratings]) --> RK[LightFM or TF-IDF ranking]
  RK --> F[factors behind each pick]
  F --> L[Llama 3.2, local]
  L --> X([the reason, in plain words])
```

**Open first:** [`recs/lightfm_pipeline.py`](https://github.com/sidddharthhahir/MovieWise-XAI/blob/main/recs/lightfm_pipeline.py), then its tests in [`recs/tests.py`](https://github.com/sidddharthhahir/MovieWise-XAI/blob/main/recs/tests.py)

**The decision:** the explanation is built from the ranking's own evidence, never generated on the side, so it can't give a reason the model didn't use. Popularity is log-scaled so one viral title can't drown out real similarity, and a test pins that down.

[Live demo](https://moviewise-demo.onrender.com/) · [Repository](https://github.com/sidddharthhahir/MovieWise-XAI) · `Django` `LightFM` `scikit-learn` `Ollama`

<br>

## siddharthahir.dev · the portfolio itself

No framework and no build step: one HTML file, English and German, with an assistant that answers from my CV.

**Open first:** [`tests/run_tests.py`](https://github.com/sidddharthhahir/portfolio/blob/main/tests/run_tests.py)

**The decision:** every size is one scale unit (`calc(N*var(--u))`), so the layout looks the same on a laptop and a 4K screen, and a narrow desktop window never falls back to the phone layout.

[Live site](https://siddharthahir.dev) · [Repository](https://github.com/sidddharthhahir/portfolio) · `HTML` `CSS` `JavaScript` `GSAP`

<br>

---

<sub>Before this: six months as an AI engineer at Firmway, tracing eight microservices, tracking model costs and moving prompts into Langfuse. Now an MSc in Data Science in Berlin. I also built <a href="https://wortsteg.com">WortSteg</a>, a German vocabulary app for people new to Germany.</sub>
