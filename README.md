<!--
  You opened the source.
  That's the hard way, and the right one.
  Say "from the source" when you write me.
-->

<p align="center">
  <i>"There is no easy way from the earth to the stars."</i><br>
  <sub>Seneca</sub>
</p>

<h1 align="center">Dayan Cabrera Corvo</h1>

<p align="center">
  <b>AI &amp; Full-Stack Engineer</b><br>
  I put language models into production<br>
  for teams that can't afford them to be wrong.
</p>

<p align="center">
  <a href="https://dayancabrera2003.github.io/">Portfolio</a> ·
  <a href="https://dayancabrera2003.github.io/assets/Dayan_Cabrera_Corvo_CV.pdf">CV</a> ·
  <a href="mailto:dayancorvo@gmail.com">dayancorvo@gmail.com</a>
</p>

<br>

### Selected work

**AI audit platform for banks and enterprises** · Chile · 2026\
Auditors ask questions about thousands of pages of evidence; agents with RAG on pgvector and an MCP server with 34 tools answer them, under human control.\
*The hard part:* an auditor can't act on a made-up answer. Every response goes through a verifier that checks each claim against its cited source, and the system held up under 50 concurrent audits with zero failures.

**Recruitment SaaS** · Spain · 2026 · Lead developer\
Ten LLM features in production: CV extraction, candidate matching and PII redaction, with model fallback and per-call cost tracking.\
*The hard part:* candidate data is personal data. Before handover I audited tenant isolation and storage, and closed every leak I found.

**Real-time speaking coach** · 2026\
Eight training modules that score pronunciation, prosody and filler words while you talk.\
*The hard part:* feedback is useless after the sentence ends. Audio streams over WebSocket into the Gemini Live API and scores come back as you speak.

### Projects

**[PerspectiVa](https://github.com/DayanCabrera2003/PerspectiVa)** · how different outlets cover the same story\
Ingests 10,000+ Spanish news articles from 8 outlets and points out what each one leaves out.\
*The hard part:* deciding that two articles with different headlines tell the same story. Sentence embeddings, clustered with DBSCAN.

**[HULK Compiler](https://github.com/DayanCabrera2003/hulk_compiler)** · Rust\
An object-oriented language, from source to native code through LLVM.\
*The hard part:* type inference across classes, inheritance and protocols, in a nine-stage pipeline where every stage has to agree.

**[Link-Chat](https://github.com/DayanCabrera2003/Link-Chat)** · Python\
Messaging and file transfer over raw Ethernet frames.\
*The hard part:* there is no TCP to lean on. Fragmentation, delivery and device discovery are built by hand.

### Stack

**AI** · Gemini, Claude, OpenAI, Google ADK, MCP, RAG, pgvector, LangSmith\
**Backend** · Python, FastAPI, PostgreSQL with row-level security, TypeScript, NestJS, Supabase\
**Frontend** · React, Next.js, Tailwind CSS\
**Cloud** · GCP, Vercel, Docker, GitHub Actions · hexagonal architecture, TDD

<br>

<p align="center">
  <sub>Still on the way · Asunción, Paraguay · UTC−3 · open to remote</sub>
</p>
