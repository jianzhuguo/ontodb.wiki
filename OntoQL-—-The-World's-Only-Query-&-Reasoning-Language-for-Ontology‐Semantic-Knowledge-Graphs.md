<html>
<body>
<!--StartFragment--><!-- obsidian --><h1 data-heading="OntoQL — The World&#x27;s Only Query &#x26; Reasoning Language for Ontology-Semantic Knowledge Graphs">OntoQL — The World's Only Query &#x26; Reasoning Language for Ontology-Semantic Knowledge Graphs</h1>
<blockquote>
<p>External promotional material · v0.2 · 2026-11-28 · Claim discipline: "the world's only" is scoped to <strong>publicly documented query languages</strong>; no monopoly claims, no "established standard" claims; all figures carry scope qualifiers (28 unit tests / 56 conformance cases / 11 patent innovations on file).</p>
</blockquote>
<hr>
<h2 data-heading="In One Sentence">In One Sentence</h2>
<p><strong>SQL doesn't understand semantics. SPARQL only queries RDF. Cypher doesn't reason. OntoQL is the only query language in the world that puts structured querying + graph computation + ontology reasoning into a single syntax — with two inventions of its own: <em>Inference at Write Time</em> and <em>Constraints as Gates</em>.</strong></p>
<p>For fifty years, query languages have each owned one slice: the one that queries tables can't reason; the one that queries graphs doesn't understand semantics; the one that does semantics ignores structure. In the AI age, machines don't need data "retrieved" — they need data they can <em>understand</em>. That gap is why OntoQL exists.</p>
<h2 data-heading="Why We Can Say &#x22;The World&#x27;s Only&#x22;">Why We Can Say "The World's Only"</h2>

Capability | SQL | SPARQL | Cypher / Gremlin | GraphQL | OntoQL
-- | -- | -- | -- | -- | --
Structured querying | ✅ | — | — | Partial | ✅
RDF / semantic data | — | ✅ | — | — | ✅
Graph traversal / algorithms | — | — | ✅ | — | ✅
Ontological reasoning (IS-A inheritance / rules) | — | Partial (external reasoner) | — | — | ✅ Native
Inference at Write Time (semantics validated the moment data lands) | — | — | — | — | ✅ Original
Constraints as Gates (same name, different meaning → rejected, never silently mismatched) | — | — | — | — | ✅ Original
Auditable derivation chains (EXPLAIN) | Query plan only | — | — | — | ✅


<p>Core modules open-sourced under Apache 2.0, with CLA / governance charter / neutrality statement / trademark / SCA supply-chain audit in place — built for a global community.</p>
<h2 data-heading="Six Worlds, One Language: How OntoQL Is Used">Six Worlds, One Language: How OntoQL Is Used</h2>
<h3 data-heading="1. The Digital World — Enterprise Data That Knows What It Is">1. The Digital World — Enterprise Data That Knows What It Is</h3>
<p>Enterprise data is a patchwork: SQL for tables, a graph DB for relationships, a vector store for similarity, APIs for third parties — four languages, four mental models. OntoQL covers the full stack with one syntax and <strong>stops dirty data at the ingress</strong>:</p>
<pre><code class="language-ontoql">-- One query across modalities: master data + relationship graph + semantic tags
SELECT c.name, c.risk_level FROM Customer c
WHERE c IS-A HighValueCustomer AND c PURCHASED Product;

-- Semantic derivation: ontology-powered, not string matching
INFER ?p IS-A SubstituteProduct WHERE ?p SHARES_CATEGORY_WITH ?main;
</code></pre>
<p><strong>Value</strong>: the native query layer for semantic data engines like OntoDB (a product + language dual-layer architecture). LLM / RAG applications no longer consume raw data — they consume data that <em>understands itself</em>. "AI-Ready" stops being an adjective and becomes a mechanism. In domestic trusted-technology (Xinchuang) procurement, it is a fully self-reliant semantic data access layer.</p>
<h3 data-heading="2. The Physical World — Semantics for Sensors and Digital Twins">2. The Physical World — Semantics for Sensors and Digital Twins</h3>
<p>The chronic disease of digital twins and IoT: tens of thousands of device IDs, and the data doesn't know <em>what it is</em>. OntoQL lets sensor events be written with a semantic vocabulary (<strong>Inference at Write Time</strong>: IS-A validation the moment data lands), and lets you query by <em>what it is</em> rather than <em>which device ID</em>:</p>
<pre><code class="language-ontoql">-- Every temperature sensor on floor 12 currently in alarm — any vendor, any batch
SELECT s FROM Floor12 WHERE s IS-A TemperatureSensor AND s.status = 'alarm';
</code></pre>
<p><strong>Value</strong>: Physical-AI / world-model training data upgrades from "raw telemetry piles" to <em>queryable assets with intent and semantic labels</em> — action-intent-outcome triples are retrievable via <code>INFER</code>, the hardest part of embodied data to obtain automatically.</p>
<h3 data-heading="3. Agents — Memory, Collaboration, and Semantic Admission">3. Agents — Memory, Collaboration, and Semantic Admission</h3>
<p>The biggest risk in multi-agent collaboration is silent mismatch from "same name, different meaning": two agents both say "priority 1–10" and mean different things. OntoQL's <strong>Constraints as Gates</strong> rejects the write and keeps the audit trail; <code>INFER</code> serves as the agent's reasoning memory, and <code>LIST ONTOLOGIES</code> lets agents discover <em>who can do what</em>:</p>
<pre><code class="language-ontoql">INFER ?task IS-A Graspable WHERE ?task HAS_OBJECT ?o AND ?o IS-A RigidObject;
LIST ONTOLOGIES;   -- discover available ontologies and capabilities in the domain
</code></pre>
<p><strong>Value</strong>: multi-agent systems speak one language to state <em>what I want to do</em> and <em>what I can yield</em> — the query layer for intent-level communication, replayable via the audit chain.</p>
<h3 data-heading="4. Autonomous Driving — Scenario Mining and Safety Constraints">4. Autonomous Driving — Scenario Mining and Safety Constraints</h3>
<p>What autonomous driving lacks isn't data volume — it's a <strong>queryable semantic scenario library</strong>: "find every cut-in scenario where a vulnerable road user was present." A pile of video can't answer that. One <code>INFER</code> can:</p>
<pre><code class="language-ontoql">INFER ?s IS-A CutInScenario
WHERE ?s HAS_AGENT ?v AND ?v IS-A Vehicle
  AND ?s INVOLVES ?p AND ?p IS-A VulnerableRoadUser;
</code></pre>
<p>Traffic rules and safety policies can be written as <strong>constraint gates</strong>: scenario labels or V2X collaboration messages that violate semantic constraints are rejected outright, never polluting the training pipeline. Intent contracts in vehicle-road-cloud collaboration (the V2X semantic layer) are queried and audited with the same syntax.</p>
<p><strong>Value</strong>: world-model data upgrades from "video piles" to a <em>searchable, rejectable, traceable semantic scenario library</em>.</p>
<h3 data-heading="5. Robots — Task Knowledge and Multi-Robot Coordination">5. Robots — Task Knowledge and Multi-Robot Coordination</h3>
<p>Robot coordination doesn't require broadcasting joint angles — it requires stating intent. OntoQL is the query layer for intent contracts: skill ontologies answer <em>who can do what</em>, <code>INFER</code> handles task decomposition, and adjudication records for contended resources (elevators, work cells, corridors) are replayable via <code>EXPLAIN</code>:</p>
<pre><code class="language-ontoql">-- Who can move this table?
INFER ?r IS-A CapableAgent WHERE ?r HAS_SKILL Lift AND ?r CAN_REACH ?table;
</code></pre>
<p><strong>Value</strong>: multi-robot systems shift from "state broadcast" to "intent query," saving multiples of coordination bandwidth (robotics domain: 4.3× link bandwidth savings across 14 tests, scoped measurement); adjudication is auditable and attributable.</p>
<h3 data-heading="6. Embedded Development — Semantic Power at the Edge">6. Embedded Development — Semantic Power at the Edge</h3>
<p>The OntoQL parser is pure Rust, GC-free, and small enough to run on edge gateways and embedded-Linux devices: <strong>the constraint gate moves to the data ingress</strong> — semantic validation on the very first bytes a device writes, so same-name-different-meaning data never even reaches the cloud. The 1.1 roadmap's binary protocol (target: −50% latency) is designed for resource-constrained links.</p>
<p><strong>Value</strong>: MCUs don't need to understand semantics; a thin parsing layer at the gateway/edge delivers <em>reject-at-write</em> — dirty data never leaves the site, saving both bandwidth and cloud storage.</p>
<hr>
<p><em>What the six worlds share: the query is about <strong>meaning</strong>, not just values — precisely the capability existing query languages collectively lack, and precisely where "the world's only" lands.</em></p>
<h2 data-heading="Closing">Closing</h2>
<p>The last fifty years of query languages belonged to SQL. The next fifty — the AI age — will belong to a language that can <em>read</em> data.</p>
<p><strong>OntoQL — Query what it means.</strong></p>
<p>🌐 ontoql.org | Core open-sourced under Apache 2.0 | Patents on file</p><!--EndFragment-->
</body>
</html>