<html><head></head><body><p><span>I found a useful implementation-oriented collection. </span><strong><span>The strongest approach combines program analysis, specification inference, concept discovery and targeted execution testing.</span></strong><span> Naming research helps detect suspicious code, but cannot establish whether business functionality is correct.</span></p><p><span>These are primary papers and author/institutional sources. This is a screened research shortlist—not yet a full reproduction of their algorithms.</span></p><p><strong><span>1. Extract what the code actually does</span></strong></p><div><div><div>
Paper | Contribution | Proposed use in CIE
-- | -- | --
Ferrante, Ottenstein & Warren — The Program Dependence Graph and Its Use in Optimization (1987) | Explicit control and data dependencies | Connect actions to their conditions and the values they affect
Reps, Horwitz & Sagiv — Precise Interprocedural Dataflow Analysis via Graph Reachability (POPL 1995) | IFDS framework for a restricted class of finite, distributive dataflow problems | Follow facts across calls, returns and wrappers
Cousot & Cousot — Abstract Interpretation (POPL 1977) | Sound approximation of program semantics through abstract domains and fixpoints | Derive ranges, possible states and properties under explicit assumptions
Calcagno et al. — Compositional Shape Analysis by Means of Bi-Abduction (POPL 2009; journal version 2011) | Compositional inference of heap-related procedure specifications | Inform reusable function summaries and modular analysis

</div></div></div><p><strong><span>The first vertical slice should be the </span><code dir="ltr">authorize()</code><span> anomaly family.</span></strong><span> It exercises extraction, delegation, contracts, uncertainty and counterexamples before we invest in the complete hierarchy. The LLM remains responsible for readable labels; the analysis determines the recorded behavior and evidence strength.</span></p></body></html>I found a useful implementation-oriented collection. **The strongest approach combines program analysis, specification inference, concept discovery and targeted execution testing.** Naming research helps detect suspicious code, but cannot establish whether business functionality is correct.

These are primary papers and author/institutional sources. This is a screened research shortlist—not yet a full reproduction of their algorithms.

**1. Extract what the code actually does**

| Paper | Contribution | Proposed use in CIE |
|---|---|---|
| Ferrante, Ottenstein & Warren — **The Program Dependence Graph and Its Use in Optimization** (1987) | Explicit control and data dependencies | Connect actions to their conditions and the values they affect |
| Reps, Horwitz & Sagiv — **Precise Interprocedural Dataflow Analysis via Graph Reachability** (POPL 1995) | IFDS framework for a restricted class of finite, distributive dataflow problems | Follow facts across calls, returns and wrappers |
| Cousot & Cousot — **Abstract Interpretation** (POPL 1977) | Sound approximation of program semantics through abstract domains and fixpoints | Derive ranges, possible states and properties under explicit assumptions |
| Calcagno et al. — **Compositional Shape Analysis by Means of Bi-Abduction** (POPL 2009; journal version 2011) | Compositional inference of heap-related procedure specifications | Inform reusable function summaries and modular analysis |

The important qualification: IFDS is precise for its supported mathematical problem class, and bi-abduction addresses heap reasoning. Neither automatically extracts arbitrary business semantics. [[research.ibm.com](https://research.ibm.com/publications/the-program-dependence-graph-and-its-use-in-optimization?utm_source=chatgpt.com)](https://research.ibm.com/publications/the-program-dependence-graph-and-its-use-in-optimization?utm_source=chatgpt.com)

**Implementation consequence:** create summaries containing inputs, outputs, reads/writes, external effects, exceptions, path conditions and unresolved dependencies. Analyze callees before concluding that a wrapper does nothing.

**2. Discover expected behavior and detect contradictions**

| Paper | Contribution | Proposed use in CIE |
|---|---|---|
| Høst & Østvold — **Debugging Method Names** (ECOOP 2009) | Checks likely mismatches between method names and implementations | Directly relevant to `authorize()` that only prints |
| Engler et al. — **Bugs as Deviant Behavior: A General Approach to Inferring Errors in Systems Code** (SOSP 2001) | Infers programmer beliefs and checks contradictions | Find inconsistent checks, cleanup and API usage |
| Kremenek et al. — **From Uncertainty to Belief: Inferring the Specification Within** (OSDI 2006) | Factor graphs combine evidence to infer specifications | Infer candidate roles from several behavioral signals |
| Ammons, Bodík & Larus — **Mining Specifications** (POPL 2002) | Learns candidate API protocols | Discover possible sequencing obligations |
| Flanagan & Leino — **Houdini, an Annotation Assistant for ESC/Java** (2001) | Generates candidate annotations and removes those refuted by checking | Candidate-rule generation followed by mechanical validation |

These papers support different forms of inference—not interchangeable guarantees. In particular, **common behavior and naming conventions produce hypotheses; they do not establish business requirements**. [[Debugging Method Names](https://www.cs.kent.edu/~jmaletic/cs63902/Papers/Host09.pdf?utm_source=chatgpt.com)](https://www.cs.kent.edu/~jmaletic/cs63902/Papers/Host09.pdf?utm_source=chatgpt.com)

For your example, we should record two separate findings:

- **Behavioral fact:** the implementation prints a constant and returns without performing another visible operation.
- **Conformance finding:** it violates authorization requirements only if those requirements are established by a contract or other authoritative evidence.

Otherwise, report a suspected stub or name mismatch.

**3. Check rules and produce counterexamples**

| Paper | Contribution | Proposed use in CIE |
|---|---|---|
| Clarke et al. — **Counterexample-Guided Abstraction Refinement** (CAV 2000) | Refines abstractions when reported counterexamples are spurious | Reduce false alarms through targeted deeper analysis |
| Ball & Rajamani — **The SLAM Project: Debugging System Software via Static Analysis** (POPL 2002) | Software model checking against API usage rules | Check protocols such as “failure must prevent fulfillment” |
| de Moura & Bjørner — **Z3: An Efficient SMT Solver** (TACAS 2008) | SMT solving infrastructure | Check path feasibility, arithmetic predicates and bounded obligations |
| Cadar, Dunbar & Engler — **KLEE: Unassisted and Automatic Generation of High-Coverage Tests for Complex Systems Programs** (OSDI 2008) | Symbolic execution and generated tests | Inform counterexample generation and executable reproductions |

CEGAR specifically addresses spurious counterexamples; SMT and symbolic execution still depend on accurate semantics, environment models and exploration limits. KLEE’s original setting is not a ready-made analyzer for every CIE language. [[link.springer.com](https://link.springer.com/chapter/10.1007/10722167_15?utm_source=chatgpt.com)](https://link.springer.com/chapter/10.1007/10722167_15?utm_source=chatgpt.com)

**4. Derive concepts and hierarchy**

| Paper | Contribution | Proposed use in CIE |
|---|---|---|
| Wille — **Formal Concept Analysis as Applied Lattice Theory** (2008) | Concepts as closed object–attribute pairs | Derive overlapping concepts from verified attributes |
| Godin, Missaoui & Alaoui — **Incremental Concept Formation Algorithms Based on Galois (Concept) Lattices** (1995) | Incremental concept-lattice construction | Update affected local concept contexts |
| Peixoto — **Hierarchical Block Structures and High-Resolution Model Selection in Large Networks** (2014) | Nested statistical graph hierarchy | Infer candidate structural groups and scales |
| Peixoto — **Inferring the Mesoscale Structure of Layered, Edge-Valued and Time-Varying Networks** (2015) | Models richer graph relationships | Preserve calls, ownership and other relationship layers |
| Andritsos & Tzerpos — **Software Clustering Based on Information Loss Minimization** (WCRE 2003) | Software-specific information-theoretic clustering | Strong comparison baseline for hierarchy quality |

FCA and graph clustering solve different problems. FCA captures shared attributes; statistical clustering captures relational structure. We should retain both rather than force every concept into one tree. [[link.springer.com](https://link.springer.com/chapter/10.1007/978-3-540-78921-5_3?utm_source=chatgpt.com)](https://link.springer.com/chapter/10.1007/978-3-540-78921-5_3?utm_source=chatgpt.com)

**5. Detect cross-service failures and ineffective recovery**

| Paper | Contribution | Proposed use in CIE |
|---|---|---|
| Yuan et al. — **Simple Testing Can Prevent Most Critical Failures: An Analysis of Production Failures in Distributed Data-Intensive Systems** (OSDI 2014) | Empirical study highlighting error-handling defects | Prioritize swallowed exceptions, empty handlers and misleading success paths |
| Alvaro, Rosen & Hellerstein — **Lineage-Driven Fault Injection** (SIGMOD 2015) | Uses successful execution lineage to select fault experiments | Target combinations that break top-up/refund recovery |
| Hawblitzel et al. — **IronFleet: Proving Practical Distributed Systems Correct** (SOSP 2015) | State-machine refinement and implementation verification | Foundation for explicitly modeled safety and liveness obligations |

LDFI is especially relevant to our execution-validation backlog. IronFleet is a reference for rigorous verification, not an automatic proof technique we can apply to an arbitrary repository without substantial modeling. [[USENIX](https://www.usenix.org/conference/osdi14/technical-sessions/presentation/yuan?cmp=em-na-na-na-newsltr_four_short_links_20150203&imm_mid=0cc072&utm_source=chatgpt.com)](https://www.usenix.org/conference/osdi14/technical-sessions/presentation/yuan?cmp=em-na-na-na-newsltr_four_short_links_20150203\&imm_mid=0cc072\&utm_source=chatgpt.com)

For top-ups, distinguish:

\[
\text{Safety: fulfillment requires established authorization}
\]

from:

\[
\text{Liveness: every debit eventually reaches fulfillment or effective refund}
\]

The second needs assumptions about provider responses, scheduler execution, durable state and retries. A refund method being called does not establish that money was returned.

**6. Keep incremental analysis fast**

**McSherry, Murray, Isaacs & Isard — Differential Dataflow (CIDR 2013)** is particularly relevant. It supports incremental computations containing iteration, including graph computations. It gives us a foundation to evaluate for maintaining derived relations after additions and deletions—not a guarantee that every analysis costs only the changed-file size. [[cidrdb.org](https://www.cidrdb.org/cidr2013/Papers/CIDR13_Paper111.pdf?utm_source=chatgpt.com)](https://www.cidrdb.org/cidr2013/Papers/CIDR13_Paper111.pdf?utm_source=chatgpt.com)

My proposed implementation order is:

| Stage | Deliverable | Acceptance evidence |
|---|---|---|
| **1** | Function effects, paths and interprocedural summaries | Detect print-only stubs, unconditional success, ignored failure and delegating wrappers |
| **2** | Contract registry, candidate-rule inference and checking | Distinguish established violations from inferred suspicions |
| **3** | Local FCA concepts and structural hierarchy | Every membership and relationship has traceable evidence |
| **4** | Targeted counterexamples and fault injection | Reproduce failed refunds, interrupted recovery and duplicate processing |
| **5** | Incremental maintenance | Compare incremental results with clean recomputation, including deletions |

Yes. **Build a small shared analysis foundation, then extend it through working vertical slices.** We should share the underlying facts and infrastructure; each algorithm can retain its own mathematical representation.

The risk is spending months building a generic framework before detecting one useful defect. The first foundation release should therefore be validated immediately against the `authorize()` examples.

I suggest these shared components:

| Shared component | What it provides | Why it matters |
|---|---|---|
| **Semantic program model** | Stable identities for symbols, operations, values, resources and source locations | Algorithms refer to the same code elements |
| **Typed relations** | Calls, control flow, data flow, reads/writes, exceptions and dependency bindings | Common inputs for behavior extraction, slicing and clustering |
| **Language semantics adapters** | Numeric behavior, dispatch, exceptions, async and framework conventions | Prevents apparently universal rules from being wrong for a language |
| **Evidence and coverage** | Revision, provenance, assumptions, unsupported constructs and unresolved calls | Every result states what was actually analyzed |
| **Summary store** | Versioned function effects and dependencies | Supports composition, reuse and targeted invalidation |
| **Contract registry** | Explicit obligations, inferred candidates and their authority | Keeps expected behavior separate from observed behavior |
| **Analysis execution** | Dependency scheduling, worklists, cancellation, budgets and checkpoints | Supports bounded, resumable analysis |
| **Incremental maintenance** | Content hashes, reverse dependencies, invalidation and deletion handling | Recomputes affected results without silently retaining stale facts |
| **Result protocol** | Findings, inferred concepts, counterexamples and analysis status | Gives answers, charts and tests one consistent interface |
| **Naming adapter** | Labels immutable analysis records | Keeps the LLM outside membership and verification decisions |

**This should extend the evidence infrastructure we already have.** Before implementation, we should inspect the latest code and map each component to existing capabilities, missing capabilities and required changes.

We also need two separate status dimensions:

| Dimension | Example values |
|---|---|
| **Analysis completion** | Complete within scope, partial, unsupported, timed out |
| **Conclusion** | Extracted fact, inferred candidate, verified within assumptions, violated, unknown |

A timeout must never become “no defect,” and an inferred rule must never become an established requirement.

The shared interface can stay simple:

```text
Analysis input:
  revision + scope + facts + contracts + assumptions

Analysis output:
  derived records + evidence + dependencies
  + coverage + conclusions + optional counterexamples
```

**Do not put every paper’s machinery into the shared layer.**

| Shared foundation | Algorithm-specific extension |
|---|---|
| Typed facts and provenance | FCA contexts and lattice operations |
| Calls and control/data relations | IFDS fact domains and transfer functions |
| Contracts and expressions | SMT encoding and solver integration |
| Graph snapshots | Stochastic block model inference |
| Execution evidence | Fault-injection planning and runtime adapters |

That boundary lets us replace an algorithm without rebuilding ingestion, evidence tracking or the UI.

I would implement the work in these slices:

| Slice | Scope | Concrete outcome |
|---|---|---|
| **0 — Foundation plus first behavior extractor** | Minimum shared schema, effects, evidence, coverage and invalidation | Accurately describe print-only functions and delegating wrappers |
| **1 — Behavioral conformance** | Explicit contracts, branch analysis and success/failure propagation | Detect fake authorization, ignored rejection and swallowed exceptions |
| **2 — Rules and concepts** | Predicate extraction, bounded checking and local FCA | Traceable rules and overlapping concepts, with LLM labels |
| **3 — Structural hierarchy** | Compare clustering candidates against reviewed examples | Evidence-backed module and domain candidates |
| **4 — Recovery execution** | State models and targeted fault injection | Reproduce ineffective refunds, interrupted schedulers and duplicate recovery |
| **5 — Performance hardening** | Profile and optimize the algorithms delivered so far | Measured incremental latency, memory and recomputation correctness |

Incremental correctness belongs in **every slice**; slice 5 adds optimization based on measurements.

The first acceptance suite should include at least: print-only authorization, unconditional success, legitimate delegation, rejected authorization ignored by the caller, exceptions converted to success, unresolved external behavior, and a code deletion that invalidates an earlier finding.
