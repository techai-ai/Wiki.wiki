<html>
<body>
<!--StartFragment--><html><head></head><body><h1>BAAI/bge-m3 — Embedding Model Wiki</h1>
<hr>
<h2>What is an Embedding?</h2>
<p>An embedding model converts text into numbers called a <strong>vector</strong>.
Similar meaning = similar numbers. That's how RAG finds relevant chunks.</p>
<pre><code>"How do I reset my password?"  → [0.91, 0.12, 0.44, ...]
"Steps to change my password"  → [0.89, 0.14, 0.41, ...]  ← very close!
"I love eating pizza"          → [0.02, 0.77, 0.11, ...]  ← very different!
</code></pre>
<hr>
<h2>What is BAAI/bge-m3?</h2>
<p><strong>BAAI</strong> = Beijing Academy of Artificial Intelligence<br>
<strong>bge</strong> = Bidirectional Generative Embeddings<br>
<strong>m3</strong> = Multi-lingual, Multi-functionality, Multi-granularity</p>
<blockquote>
<p>The only open source model that does dense + sparse + multi-vector search
all from a single model — for free.</p>
</blockquote>
<hr>
<h2>Why We Chose It</h2>

Reason | Why It Matters for Us
-- | --
8192 token context | Our chunks can be large (1500 chars). Most models only handle 512 tokens.
1024 dimensions | Higher dimensions = richer meaning = better search quality
Hybrid search built in | Same model gives dense + sparse vectors. No extra model needed.
100% free, runs locally | Zero cost. No API key. Perfect for our zero-dollar project.
Multilingual | English now, any language later. Future proof.
Top MTEB benchmark | Best open source model for retrieval tasks — proven by benchmarks.


<hr>
<h2>Quick Setup</h2>
<pre><code class="language-bash">uv add FlagEmbedding
</code></pre>
<hr>
<h2>One Line to Remember</h2>
<blockquote>
<p><strong>"bge-m3 converts our chunks into vectors so Qdrant can find the
most relevant ones — using both meaning AND keywords — free, local,
ready for hybrid search and Graph RAG."</strong></p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>