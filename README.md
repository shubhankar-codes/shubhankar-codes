<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/rooftop.webp" />
    <img src="./assets/rooftop.svg" width="100%" alt="Shubhankar Mishra — Ship · Learn · Repeat" />
  </picture>
</p>

<p align="center">
  I’m a CSE (AI) student building full-stack apps and exploring distributed systems.
</p>

### Selected projects

<details>
  <summary><img src="./assets/server.svg" width="20" align="absmiddle" alt="" /> &nbsp;<strong><a href="https://github.com/shubhankar-codes/ARGUS-Load-Balancer">ARGUS</a></strong> · Testing deep Q-learning for HTTP load balancing.</summary>

  <p><img src="./assets/argus-flow.svg" width="100%" alt="A FastAPI router sends each HTTP request to one of five workers." /></p>

  The router estimates when each worker will be free. If the Double DQN models disagree too much or predict too high a cost, the router falls back to that estimate.

  [View the routing code →](https://github.com/shubhankar-codes/ARGUS-Load-Balancer/blob/main/router/main.py)
</details>

<details>
  <summary><img src="./assets/book.svg" width="20" align="absmiddle" alt="" /> &nbsp;<strong><a href="https://github.com/shubhankar-codes/LegalMind-RAG">LegalMind</a></strong> · Answers questions about Indian law with page-level citations.</summary>

  <p><img src="./assets/legalmind-flow.svg" width="100%" alt="A question goes through vector search to find passages for a cited answer." /></p>

  MongoDB searches indexed PDF passages for evidence. If the assistant can’t support an answer or verify its citations, it tells the reader there isn’t enough evidence.

  [View the vector search code →](https://github.com/shubhankar-codes/LegalMind-RAG/blob/main/artifacts/api-server/src/rag/vector-search.ts)
</details>

<details>
  <summary><img src="./assets/link.svg" width="20" align="absmiddle" alt="" /> &nbsp;<strong><a href="https://github.com/shubhankar-codes/LinkPebble">LinkPebble</a></strong> · Short links with smart redirects and click analytics.</summary>

  <p><img src="./assets/linkpebble-flow.svg" width="100%" alt="LinkPebble checks a short URL in PostgreSQL before redirecting the visitor." /></p>

  Each visit checks PostgreSQL so edits, expiry dates and click limits take effect immediately. Redis caches QR images.

  [View the redirect code →](https://github.com/shubhankar-codes/LinkPebble/blob/main/src/controllers/redirect.js)
</details>

<details>
  <summary><img src="./assets/notebook.svg" width="20" align="absmiddle" alt="" /> &nbsp;<strong><a href="https://github.com/shubhankar-codes/Learn_RAG_withme">Learn RAG with Me</a></strong> · A Python notebook on chunking, embeddings and retrieval.</summary>

  <p><img src="./assets/learn-rag-flow.svg" width="100%" alt="Text chunks become embeddings, which are compared with a query to rank the closest passages." /></p>

  The notebook splits documents into passages, encodes them with Sentence Transformers and ranks them by cosine similarity to a question.

  [Open the notebook →](https://github.com/shubhankar-codes/Learn_RAG_withme/blob/main/Learn_RAG_withme.ipynb)
</details>

<p align="center">
  <a href="https://www.linkedin.com/in/shubhankar-codes">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://github.com/shubhankar-codes?tab=repositories">GitHub</a> &nbsp;·&nbsp;
  <a href="https://leetcode.com/u/shubhankar-codes/">LeetCode</a>
</p>
