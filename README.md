# PaperLong

A web app that helps computer science students understand a research paper section by section, with every summary point linked to its source passage.

> **Status:** planning. There is no code yet.

## Planned features

Must-have:

1. **Paper import** – upload a PDF or paste an arXiv link.
2. **Section detection** – split a paper into its own sections, for one-column and two-column layouts.
3. **Section summaries** – summarise each section and explain difficult terms briefly.
4. **Source links** – click a summary point to open the PDF at the source passage.
5. **Saved papers** – process each paper once and reopen it later.

Later, if time allows: evidence links between sections, questions about a paper, and multi-paper synthesis.

## Planned technology (not final)

| Part | Choice |
|---|---|
| Frontend | React (TypeScript) |
| Backend | Python with FastAPI |
| Database | PostgreSQL |
| AI | LLM called through an API |
| Paper parsing | arXiv HTML when available; otherwise GROBID, Docling or MinerU, chosen after a trial |

## How we measure success

- Readers answer at least 7 of 10 quiz questions about a paper correctly.
- They do better than readers of summaries made with a simple LLM prompt, with a similar reading time.
- At least 90% of summary sentences have a correct supporting source.

## Team

| Member | Main area |
|---|---|
| Hào | Team lead, core RAG (paper parsing, chunking, retrieval) |
| Đạt | RAG research with Hào, summaries, source links, evaluation |
| Nhân | App backend with Khoa, CI, requirements |
| Khoa | App frontend with Nhân, interface design |

## Working rules

- Do not push directly to `main`. Create a branch and open a pull request.
- At least one other member reviews each pull request within 48 hours.
- Work is done when it is merged, runs on another member's machine and has run instructions.
- Never commit API keys or passwords. Keep them in a local `.env` file, which Git ignores.
