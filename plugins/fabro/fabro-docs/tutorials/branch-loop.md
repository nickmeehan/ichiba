---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.fabro.sh/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.fabro.sh/llms.txt
> Use this file to discover all available pages before exploring further.

# Branch & Loop

> Conditionals, test validation loops, and max_visits

This tutorial builds an implement-test-fix loop — the agent writes code, runs tests, and if they fail, fixes the code and tries again. No human intervention needed.

## The workflow

![Branch-Loop workflow: Start → Plan → Implement → Validate → Tests passing? → Pass to Exit or Fix back to Implement](https://mintcdn.com/qltysoftware-21b56213/G7Im2lhV2VdE8zmz/images/tutorial-branch-loop.svg?fit=max\&auto=format\&n=G7Im2lhV2VdE8zmz\&q=85\&s=c07f31a76025a284635c4b80ccf1f929)

```dot title="branch-loop.fabro" theme={"languages":{"custom":["/languages/dot.json","/languages/fabro.json"]}}
digraph BranchLoop {
    graph [goal="Create a Python script that passes its test suite"]
    rankdir=LR

    start [shape=Mdiamond, label="Start"]
    exit  [shape=Msquare, label="Exit"]

    plan      [label="Plan", prompt="Plan a small Python script (fizzbuzz.py) and a test file (test_fizzbuzz.py) using pytest. Describe what you will create.", shape=tab, reasoning_effort="low"]
    implement [label="Implement", prompt="Create fizzbuzz.py and test_fizzbuzz.py as planned. Write the files to disk."]
    validate  [label="Validate", shape=parallelogram, script="python3 -m pytest test_fizzbuzz.py -v 2>&1 || true"]
    gate      [shape=diamond, label="Tests passing?"]

    start -> plan -> implement -> validate -> gate
    gate -> exit      [label="Pass", condition="outcome=succeeded"]
    gate -> implement [label="Fix"]
}
```

```bash theme={"languages":{"custom":["/languages/dot.json","/languages/fabro.json"]}}
fabro run docs/internal/demo/05-branch-loop.fabro
```

## Command nodes

The `validate` node has `shape=parallelogram`, making it a **command node**. It runs a shell script and captures the output:

```dot theme={"languages":{"custom":["/languages/dot.json","/languages/fabro.json"]}}
validate [label="Validate", shape=parallelogram, script="python3 -m pytest test_fizzbuzz.py -v 2>&1 || true"]
```

The `|| true` ensures the command always exits successfully — this way the node itself doesn't fail even when tests fail. The test output is captured as `command.output` in the [run context](https://docs.fabro.sh/execution/context.md) for downstream nodes to use.

## Conditional branching

The `gate` node has `shape=diamond`, making it a **conditional node**. It evaluates outgoing edge conditions against the current run context:

```dot theme={"languages":{"custom":["/languages/dot.json","/languages/fabro.json"]}}
gate [shape=diamond, label="Tests passing?"]

gate -> exit      [label="Pass", condition="outcome=succeeded"]
gate -> implement [label="Fix"]
```

* If the previous stage (`validate`) succeeded → take the "Pass" edge to `exit`
* Otherwise → take the unconditional "Fix" edge back to `implement`

The `condition="outcome=succeeded"` checks the status of the most recently completed stage. An edge without a `condition` acts as the default fallback.

### Condition expressions

Conditions support more than just equality checks:

```dot theme={"languages":{"custom":["/languages/dot.json","/languages/fabro.json"]}}
// Numeric comparisons
gate -> fast [condition="context.score > 80"]

// Substring matching
gate -> alert [condition="context.log contains error"]

// Boolean logic
gate -> deploy [condition="outcome=succeeded && context.tests_passed=true"]

// Negation
gate -> retry [condition="!outcome=succeeded"]
```

See [Transitions](https://docs.fabro.sh/workflows/transitions.md) for the full condition grammar.

## The fix loop

When tests fail, execution loops back to `implement`. The agent receives context about what happened — the test output and failure details — so it can fix the issues:

```
start → plan → implement → validate → gate → [Fix] → implement → validate → gate → [Pass] → exit
```

Each time `implement` runs, it sees the previous test output in its preamble, guiding the fix.

## Preventing infinite loops

This workflow has no explicit loop limit, but in production you should add one. Use `max_visits` to cap how many times a node can execute:

```dot theme={"languages":{"custom":["/languages/dot.json","/languages/fabro.json"]}}
implement [label="Implement", max_visits=3, prompt="..."]
```

After 3 visits, Fabro terminates the run rather than looping forever. You can also set a graph-level limit:

```dot theme={"languages":{"custom":["/languages/dot.json","/languages/fabro.json"]}}
graph [max_node_visits="20"]
```

## Fixed-count loops

Sometimes you want a node to execute exactly N times before moving on — for example, running an improvement pass 5 times. Use `internal.node_visit_count` in an edge condition:

```dot theme={"languages":{"custom":["/languages/dot.json","/languages/fabro.json"]}}
digraph FixedLoop {
    graph [goal="Run an improvement loop 5 times"]
    rankdir=LR

    start [shape=Mdiamond, label="Start"]
    exit  [shape=Msquare, label="Exit"]

    improve [label="Improve", prompt="Pick an area and improve it."]
    gate    [shape=diamond, label="5 Done?"]

    start -> improve -> gate
    gate -> exit    [condition="context.internal.node_visit_count >= 5"]
    gate -> improve
}
```

The engine tracks how many times each node has been visited. When `gate` has been visited 5 times, the condition matches and execution advances to `exit`. The unconditional edge back to `improve` serves as the default fallback for earlier visits.

## Node type summary

This workflow uses four node types:

| Node | Shape | What it does |
| - | - | - |
| `plan` | `tab` | Single LLM call, no tools |
| `implement` | `box` (default) | Agent with tool access |
| `validate` | `parallelogram` | Runs a shell script |
| `gate` | `diamond` | Routes based on conditions |

## What you've learned

* **Command nodes** (`shape=parallelogram`) run shell scripts and capture output
* **Conditional nodes** (`shape=diamond`) route execution based on edge conditions
* **Loops** are just edges that point backward — the agent receives prior context on each visit
* **`max_visits`** prevents infinite loops
* **`internal.node_visit_count`** in edge conditions enables fixed-count loops
* Unconditional edges act as default fallbacks

## Next

> [card] [Parallel Review](https://docs.fabro.sh/tutorials/parallel-review.md)
>
> Fan out to concurrent branches and merge the results.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.