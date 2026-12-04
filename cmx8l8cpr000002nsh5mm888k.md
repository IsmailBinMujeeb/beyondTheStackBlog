---
title: "fast-anything: Harness Rust’s Speed Without Rewriting Your Entire App"
seoTitle: "fast-anything: Speed Up Python with Rust Without Rewriting Everything"
seoDescription: "Discover how fast-anything uses AI to rewrite Python bottlenecks in Rust, delivering up to 116× faster performance without rewriting your entire application."
datePublished: 2026-12-04T06:13:38.196Z
cuid: cmx8l8cpr000002nsh5mm888k
slug: fast-anything-harness-rust-s-speed-without-rewriting-your-entire-app
cover: https://cdn.hashnode.com/uploads/covers/67aede0738c0c4fff22f37b2/57205a23-02a1-4584-8c98-1ab70ac73c60.png
tags: artificial-intelligence, python, performance, rust, developer-tools

---

## The Myth, the Reality, and a Tool That Bridges the Gap

It’s a running joke in the developer community that if you rewrite your codebase in Rust, it magically becomes *a thousand times* faster. The truth is more nuanced. You don’t need to port every line of Python, Java or JavaScript to get a noticeable performance lift, just the slowest part of your program.

Enter **fast-anything**, an open‑source assistant that automates this selective rewriting. It identifies the 5 % of your code that really hurts, rewrites that fragment in Rust, and swaps it in while keeping the rest of your stack untouched. The result? In one example, a Python script that spent nearly five seconds scanning names for close matches dropped to just 42 milliseconds after a single function was moved to Rust.

## Why Target Only the Slowest Functions?

The most performance gains come from *the few* hot spots, not from tinkering with the rest of the code. Modern profilers make it easy to spot those spots:

- **Flame graphs** show how much time each function consumes, including the calls it makes.
- fast-anything runs a profiler for your chosen language, ranks every function by its share of the total runtime, and ignores any routine that takes less than 2 % of the time.

Once a candidate is found, the tool uses an AI code generator (Claude or Codex) to produce an equivalent Rust implementation. It then verifies that the new function is *deterministic*, it must return the same output for every input and rely only on plain data types (numbers, strings, lists). If the function interacts with files, sockets, or other side effects, fast-anything won’t touch it.

## How fast-anything Works Under the Hood

1. **Profiling the App**\
   The tool executes your program with its native profiler, recording how long each function runs, including nested calls.
2. **Selecting Candidates**\
   Functions that dominate the runtime are flagged. Anything below the 2 % threshold is skipped to avoid unnecessary work.
3. **Rewriting in Rust**\
   For each candidate, an AI model rewrites the function. The rewrite may also lift an entire loop out of the call boundary, so Python only enters Rust once instead of thousands of times.
4. **Testing the Swap**\
   fast-anything captures real inputs and outputs while the original function runs. After building the Rust version, it feeds the same data back and confirms the outputs match. It deliberately withholds some samples to guard against the AI copying the answers. It also injects edge cases, empty lists, infinity, non‑English strings, to ensure robustness.
5. **Safety Switch**\
   If the Rust version is slower, mismatches the original, or fails on edge cases, the tool keeps the original function active. Switching between the two implementations is as simple as toggling an environment variable.

## The Numbers Don’t Lie

In the showcased example a script that generates 700 customer names, introduces typos in a third of them, and then compares every pair for a one or two character difference, the Python implementation needed roughly 5 seconds to finish. After fast-anything rewrote the core string‑distance calculation to Rust, the total runtime plunged to 42 milliseconds: a **116‑fold** speedup.

Not all of this comes from Rust’s zero‑cost abstractions, the rewrite also.

- Eliminates overhead from crossing the language boundary millions of times.
- Distributes the work across all CPU cores, letting the computation run in parallel.

In another benchmark, a Java version of the same task saw an 11× speedup within the function but only a 3× improvement for the whole application due to the JVM startup time. fast-anything’s approach sidesteps such global overheads by keeping the main language’s runtime intact.

## When Is This Technique Worthwhile?

| Scenario | fast-anything Likely Helps | Why |
| --- | --- | --- |
| Heavy CPU‑bound loops (parsing, matching, math) | ✅ | Replacing a single hot function can cut the majority of runtime. |
| I/O‑bound services (databases, APIs) | ❌ | Profilers won’t find a single slow function; latency dominates. |
| Applications with many small bottlenecks | ❌ | No single candidate crosses the 2 % threshold; rewrite may not pay off. |
| Projects that already use Rust bindings (e.g., Pydantic) | ✅ | Extends the trend of moving critical parts to Rust for performance. |

If your profiler shows no function takes a significant portion of the run, or if your app spends most of its time waiting on external resources, fast-anything may not deliver a noticeable gain.

## Caveats and Considerations

- **Determinism Only**: The tool can only rewrite pure functions. Anything that reads files, opens sockets, or depends on global state is left untouched.
- **Maintenance Load**: The generated Rust code lives in your repository. It can be toggled off, but you’re still responsible for keeping it in sync with future changes to the original Python logic.
- **Initial Setup**: You need to install the tool and understand how to run a profiler for your language. The learning curve is modest, but it’s a worthwhile investment if you’re aiming for measurable speedups.

## Takeaway

fast-anything offers a pragmatic path to Rust’s performance without the commitment of a full rewrite. By letting AI do the heavy lifting and rigorously validating the output, it lets you focus on business logic while still reaping the benefits of a compiled language.

If you’re running into performance bottlenecks and wonder whether a quick port to Rust could help, give fast-anything a spin. Run a profiler first; if the heat map points to a single hot spot, a 10‑fold or more speedup could be within reach just a few lines of Rust and a bit of AI wizardry.