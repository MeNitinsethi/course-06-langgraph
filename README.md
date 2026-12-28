# Course 06 - LangGraph Concepts: Durable Graph Workflows

Part of the Unwrapping AI complete course. Pure English, original lessons,
beginner-first: every concept starts with a story, then plain-English
theory, a real-world case, build-along code, common mistakes, an exercise,
an interview angle and a checkpoint.

## Honesty note, read first

This module teaches LangGraph concepts, but the runnable code is a small
original teaching engine written with the Python standard library only
(`src/course06/engine.py`). **LangGraph itself is not installed in this
course environment, is not imported anywhere, and no LangGraph benchmark
or production claim is made.** That is deliberate: learners see every
moving part (nodes, edges, reducers, checkpoints, interrupts) with nothing
hidden, then transfer the concepts to the real library using the mapping
table below. API names in the real library can change between versions;
check the current LangGraph documentation when you install it.

## Outcome

Turn a fragile agent script into a durable graph workflow: named nodes,
conditional routing, explicit state with reducers, checkpoints after every
step, resume after crash without redoing completed work, human approval
interrupts before irreversible actions, fan-out/fan-in, guarded loops,
sub-graphs, streaming progress, error routes, node-by-node tests, tracing,
and an API service shape.

## Lessons (15)

1. Why graphs beat long prompt chains
2. Nodes, edges and conditional routing
3. State schemas and state updates
4. Reducers: merging parallel results safely
5. Checkpoints: saving progress after every step
6. Resume after crash without redoing work
7. Human-in-the-loop interrupts and approvals
8. Parallel branches: fan-out and fan-in
9. Loops inside graphs with exit guards
10. Sub-graphs: reusable workflow pieces
11. Streaming graph progress to a user interface
12. Error nodes and fallback routes
13. Testing graphs node by node
14. Observability: tracing a graph run end to end
15. Deploying a graph service with an API

Lesson files are in `lessons/`, in order. Also included: `exercises/`
(5 graded exercises), `interview-questions.md` (10 questions with model
answers and traps, plus rapid fire) and `cheat-sheet.md` (one page).

## Module build

A resumable research workflow graph over a synthetic corpus (Harbour
Library, invented for this course; 6 handbook documents and 4 FAQ entries):

```text
validate --(ok)--> search --> draft --> publish --> END
    |                 ^                    ^
    +--(invalid)--> error_report           | interrupt_before(publish):
                                           | human approval required
draft --(raises)--> fallback_draft --------+
approval rejected --> rejected --> END

search is a sub-graph: parallel fan-out (handbook branch, FAQ branch)
merged through append-unique reducers, then a rank node.
```

Search is keyword-overlap scoring, drafting is extractive with source
citations, and publishing refuses to run without approval in state as a
second line of defence behind the interrupt.

## Concept mapping: teaching engine to real LangGraph

Generic concept mapping for transfer. Verify exact names and signatures
against the current LangGraph documentation for your installed version.

| Concept | This teaching engine | Real LangGraph (generic) |
|---|---|---|
| Graph builder | `GraphBuilder`, `compile()` | `StateGraph`, `compile()` |
| Node | `add_node(name, fn)` returning state updates | `add_node(name, fn)` returning partial state |
| Plain edge | `add_edge(a, b)`, `END` | `add_edge(a, b)`, `START` / `END` |
| Conditional routing | `add_conditional_edges(a, router, mapping)` | `add_conditional_edges(a, router, mapping)` |
| State schema | documented keys plus `REDUCERS` dict | `TypedDict` state, `Annotated` fields |
| Reducers | `"append_unique"`, `"add"`, `"merge_dict"` | reducer functions on annotated fields |
| Checkpoints | JSON file per thread, atomic replace | checkpointer object (memory or database) |
| Thread identity | `thread_id` plus checkpoint path | `thread_id` in run config |
| Resume | `invoke(resume=True, checkpoint_path=...)` | invoke again with same thread config |
| Human approval | `interrupt_before(node, reject_to=...)`, `approval=` | interrupt points, resume with a decision command |
| Parallel branches | `add_parallel(name, branches)`, sequential merge | concurrent branches, dynamic fan-out (Send-style) |
| Sub-graph | `add_subgraph(name, graph, input_keys, output_keys)` | compiled graph added as a node |
| Streaming | `stream()` generator of event dicts | stream modes for updates, values, messages |
| Error routes | `on_error(node, fallback)` | conditional routing after error-handling nodes |
| Loop guard | `max_steps`, status `loop_guard` | recursion limit on execution |
| Tracing | sequenced trace events in checkpoint | tracing integrations and run metadata |
| Service | stdlib WSGI `application` in `service.py` | your API server around the compiled graph |

## Run

```bash
python3 -m unittest discover -s tests -v
python3 src/evaluate.py
PYTHONPATH=src python3 src/run.py
PYTHONPATH=src python3 src/run.py "rainwater garden water saving"
PYTHONPATH=src python3 -m course06.service   # teaching server on port 8006
```

No third-party dependencies. Python 3.11+ standard library only. No API
keys, no network calls in tests or evaluation, synthetic data only.

## Measured results

From `outputs/metrics.json`, generated by `python3 src/evaluate.py` on the
synthetic corpus with the query "solar panels electricity saving":

- Approval flow: phase 1 executes validate, search, draft and stops
  interrupted before publish; publish is blocked (empty published summary).
  Resuming without approval stays interrupted and executes zero nodes.
  Resuming with approval executes only publish; the 3 completed nodes are
  not redone. Final state status: published.
- Crash resume: stopping after search (simulated crash point) leaves
  validate and search completed; resume executes draft only, then approval
  executes publish. Completed nodes not redone: 2.
- Rejection flow: executes only the rejected node; final status
  rejected_by_human; published summary stays empty.
- Invalid input route: a two-letter query executes validate then
  error_report; final status rejected_input.
- Sub-graph: search internally executes fan_out_search then rank.
- Streaming: a fresh run to the interrupt emits 13 events; node_end order
  is validate, search, draft.
- Trace: 18 sequenced events across interrupt and approved resume, carried
  in the checkpoint as one continuous audit history.
- Checkpoint size: about 4,146 bytes at the interrupt and about 5,222
  bytes final (exact values in the metrics file; they vary by a byte or
  two between runs because trace durations are recorded).
- Loop guard scenario: a retry loop with max_steps 5 stops with status
  loop_guard after exactly 5 steps.
- Error route scenario: a query with no matching sources takes the
  fallback_draft route, records 1 error, still waits for approval, and
  publishes the honest fallback only after approval.
- Tests: 22 unit tests, all passing, standard library only.

## Honest limits

- This is not LangGraph. The engine teaches the same concepts with visible
  mechanics; it has none of the real library's ecosystem, integrations,
  concurrency or production hardening. Transfer uses the mapping table.
- Parallel branches run sequentially in fixed branch order. Merge
  semantics through reducers are real and tested; no parallel speed-up is
  claimed or measured.
- Checkpoints are one JSON file per thread on local disk. Production needs
  a shared, durable, access-controlled checkpointer, retention rules and
  graph versioning for paused threads.
- The WSGI service uses the standard-library teaching server. It shows the
  API shape (health, run, approve, state) with no authentication, rate
  limiting, TLS or scaling. The approve endpoint in production is the
  publishing key and must be guarded accordingly.
- Search is keyword overlap and drafting is extractive over 10 invented
  documents. Metrics prove workflow mechanics (blocking, resume counts,
  routing, tracing), not research quality.
- Exactly-once side effects are not guaranteed by checkpointing alone; the
  crash window between a node's side effect and its checkpoint needs
  idempotency design, as Lesson 6 explains.

## Status

Prepared locally for Nitin approval before GitHub publishing. Nothing has
been posted or published.
