<html>
<body>
<!--StartFragment--><!-- obsidian --><h1 data-heading="OntoQL — The World&#x27;s Only Six-Modality Ontology-Semantic Query &#x26; Reasoning Language">OntoQL — The World's Only Six-Modality Ontology-Semantic Query &#x26; Reasoning Language</h1>
<blockquote>
<p>External promotional material · v0.3 · 2026-11-28 · Claim discipline: "the world's only" is scoped to <strong>publicly documented query languages</strong>, with the core anchor being <em>"ontology reasoning × multimodal, natively in one statement"</em>; no monopoly claims, no "established standard" claims; all figures carry scope qualifiers (344 tests in the reference implementation / 56 conformance cases / 11 patent innovations on file).</p>
</blockquote>
<hr>
<h2 data-heading="In One Sentence">In One Sentence</h2>
<p><strong>SQL doesn't understand semantics. SPARQL only queries RDF. Cypher doesn't reason. Extension stacks are assemblies. OntoQL is the only query language in the world that fuses spatiotemporal, time-series, relational, graph, vector, and ontological reasoning natively — one type system, one syntax, one optimizer — with two inventions of its own: <em>Inference at Write Time</em> and <em>Constraints as Gates</em>.</strong></p>
<p>For fifty years, query languages each owned one slice. In the multimodal era, everyone now tries to "assemble" six capabilities — but what they assemble is six extensions, six type systems, six execution paths. OntoQL has been one thing from the first line of code: a single <code>WHERE</code> clause can mix <code>IS-A</code>, <code>ST_WITHIN</code>, <code>SIMILAR TO</code>, and <code>TRENDING UP</code>. That gap is why OntoQL exists.</p>
<h2 data-heading="Why We Can Say &#x22;The World&#x27;s Only&#x22;">Why We Can Say "The World's Only"</h2>

Capability | SQL | SPARQL + GeoSPARQL | Cypher / GQL | SQL extension stacks* | OntoQL
-- | -- | -- | -- | -- | --
Relational querying | ✅ | — | — | ✅ | ✅
Graph traversal / algorithms | — | Partial | ✅ | Assembled | ✅ Native
Vector retrieval (similarity / fingerprints) | — | — | External index | Extension | ✅ Native (HNSW/IVF, Tanimoto/Hamming)
Spatiotemporal / time-series (spatial predicates, trend / anomaly) | Extension | ✅ (spatial) | — | Extension | ✅ Native (ST_*, TRENDING, ANOMALY)
Ontological reasoning (IS-A inheritance / OWL 2 RL / rules) | — | Partial (external reasoner) | — | — | ✅ Native, in-kernel
Inference at Write Time (reasoning + validation the moment data lands) | — | — | — | — | ✅ Original
Constraints as Gates (semantic contradictions never enter the store) | — | — | — | — | ✅ Original
Cross-modal fusion in one statement (everything above in one WHERE) | — | — | — | — | ✅ Original


<p>Core modules open-sourced under Apache 2.0, with CLA / governance charter / neutrality statement / trademark / SCA supply-chain audit in place. The standardization path is already mapped: <em>de facto standard first → align with the GQL extension surface → national association/industry standards → ISO/GB-T when the time is right</em>.</p>
<h2 data-heading="Six Worlds, One Language: How OntoQL Is Used">Six Worlds, One Language: How OntoQL Is Used</h2>
<h3 data-heading="1. The Digital World — Enterprise Data That Knows What It Is">1. The Digital World — Enterprise Data That Knows What It Is</h3>
<p>Enterprise data is a patchwork: SQL for tables, a graph DB for relationships, a vector store for similarity, APIs for third parties. OntoQL covers the full stack with one syntax and stops dirty data at the ingress:</p>
<pre><code class="language-ontoql">SELECT c.name, c.risk_level FROM Customer c
WHERE c IS-A HighValueCustomer AND c PURCHASED Product;
INFER ?p IS-A SubstituteProduct WHERE ?p SHARES_CATEGORY_WITH ?main;
</code></pre>
<p><strong>Value</strong>: the native query layer for semantic data engines; LLM/RAG applications consume data that <em>understands itself</em>. "AI-Ready" stops being an adjective and becomes a mechanism. In domestic trusted-technology (Xinchuang) procurement, a fully self-reliant semantic data access layer.</p>
<h3 data-heading="2. The Physical World — Semantics for Sensors and Digital Twins">2. The Physical World — Semantics for Sensors and Digital Twins</h3>
<p>Tens of thousands of device IDs, and the data doesn't know <em>what it is</em>. OntoQL queries by <em>what it is</em>, not <em>which device ID</em>:</p>
<pre><code class="language-ontoql">SELECT s FROM Floor12 WHERE s IS-A TemperatureSensor AND s.status = 'alarm';
</code></pre>
<p><strong>Value</strong>: Physical-AI / world-model training data upgrades from "raw telemetry piles" to <em>queryable assets with intent and semantic labels</em> — action-intent-outcome triples are retrievable via <code>INFER</code>.</p>
<h3 data-heading="3. Agents — Memory, Collaboration, and Semantic Admission">3. Agents — Memory, Collaboration, and Semantic Admission</h3>
<p>The biggest risk in multi-agent systems is silent mismatch from "same name, different meaning." OntoQL's constraint gates reject the write and keep the audit trail; <code>INFER</code> serves as the reasoning memory, <code>MATCH</code> discovers capabilities:</p>
<pre><code class="language-ontoql">INFER ?task IS-A Graspable WHERE ?task HAS_OBJECT ?o AND ?o IS-A RigidObject;
</code></pre>
<p><strong>Value</strong>: agents state <em>what I want to do</em> and <em>what I can yield</em> in one language — the query layer for intent-level communication, replayable and recomputable.</p>
<h3 data-heading="4. Autonomous Driving — Scenario Mining and Safety Constraints">4. Autonomous Driving — Scenario Mining and Safety Constraints</h3>
<p>What autonomous driving lacks isn't volume — it's a <strong>queryable semantic scenario library</strong>:</p>
<pre><code class="language-ontoql">INFER ?s IS-A CutInScenario
WHERE ?s HAS_AGENT ?v AND ?v IS-A Vehicle
  AND ?s INVOLVES ?p AND ?p IS-A VulnerableRoadUser;
</code></pre>
<p>Traffic rules and safety policies become constraint gates: violating scenario labels or V2X messages are rejected outright, never polluting the training pipeline.</p>
<p><strong>Value</strong>: world-model data upgrades from "video piles" to a <em>searchable, rejectable, traceable semantic scenario library</em>.</p>
<h3 data-heading="5. Robots — Task Knowledge and Multi-Robot Coordination">5. Robots — Task Knowledge and Multi-Robot Coordination</h3>
<p>Coordination doesn't require broadcasting joint angles — it requires stating intent. Skill ontologies answer <em>who can do what</em>; contended-resource adjudications are replayable:</p>
<pre><code class="language-ontoql">GRAPH MATCH (r:Robot)-[can_reach]->(t:WorkCell) WHERE t.id = 'WC-07' RETURN r;
</code></pre>
<p><strong>Value</strong>: from "state broadcast" to "intent query," saving multiples of coordination bandwidth (robotics domain: 4.3× link bandwidth savings across 14 tests, scoped measurement); adjudication is auditable and attributable.</p>
<h3 data-heading="6. Embedded Development — Semantic Power at the Edge">6. Embedded Development — Semantic Power at the Edge</h3>
<p>A pure-Rust, GC-free parser and storage kernel run on edge gateways and embedded devices (three-tier edge deployment: one architecture from ESP32 to cloud servers). The constraint gate moves to the data ingress — dirty data never reaches the cloud.</p>
<p><strong>Value</strong>: MCUs don't need to understand semantics; a thin parsing layer at the gateway delivers <em>reject-at-write</em> — saving both bandwidth and cloud storage.</p>
<hr>
<p><em>What the six worlds share: the query is about <strong>meaning</strong>, not just values. Competitors can assemble the same capabilities — what they cannot assemble is a native, unified type system, optimizer, and reasoning kernel. That is where "the world's only" lands.</em></p>
<h2 data-heading="Closing">Closing</h2>
<p>The last fifty years of query languages belonged to SQL. The next fifty — the AI age — will belong to a language that can <em>read</em> data.</p>
<p><strong>OntoQL — Query what it means.</strong></p>
<p>🌐 ontoql.org | Core open-sourced under Apache 2.0 | Patents on file | Reference implementation: OntoDB</p><!--EndFragment-->
</body>
</html>