---
title: "The 17-Million-Line Proof: How AI Shattered the Timeline for Mathematics’ Greatest Unsolved Problem"
seoTitle: "AI Just Solved the Riemann hypothesis"
seoDescription: "For 167 years, the Riemann hypothesis stood as the ultimate Everest of pure mathematics. "
datePublished: 2026-11-29T10:06:35.200Z
cuid: cmx1oco2c000008ldeid8eujs
slug: the-17-million-line-proof-how-ai-shattered-the-timeline-for-mathematics-greatest-unsolved-problem
cover: https://cdn.hashnode.com/uploads/covers/67aede0738c0c4fff22f37b2/befa7cca-08e0-4767-b0d4-01c92afbbd80.png
ogImage: https://cdn.hashnode.com/uploads/og-images/67aede0738c0c4fff22f37b2/1732b403-1cbb-4de6-8fd5-9c43a0231b5e.png
tags: ai, lean, riemann, claude, mathematical, riemann-hypothesis

---

For 167 years, the Riemann hypothesis stood as the ultimate Everest of pure mathematics. It was a problem so notoriously difficult that even modern breakthroughs felt incremental, prompting Fields Medalist Terence Tao to predict that fully proving it would require a human-AI hybrid effort lasting until roughly 2050.

That timeline just collapsed.

In a development that has sent shockwaves through the scientific community, mathematician Levent Alpoge announced a complete proof of the hypothesis. The catch? It wasn't written in traditional mathematical prose across a standard journal paper. Instead, it emerged from a 41-day continuous dialogue with Anthropic’s Claude, yielding a staggering 17 million lines of code written in Lean—a formal proof language.

The announcement has ignited an unprecedented crisis in higher mathematics, raising fundamental questions about what it means to "solve" a problem when the solution exists beyond the limits of human comprehension.

---

## The 167-Year-Old Prime Puzzle

To understand the magnitude of Alpoge's claim, one must first look back to 1859. The German mathematician Bernhard Riemann discovered a mathematical formula capable of predicting the distribution of prime numbers—those fundamental building blocks of arithmetic divisible only by one and themselves.

Riemann’s formula, however, came with a massive condition: its precision relied entirely on a set of special mathematical points (known as non-trivial zeros) falling perfectly along a single straight line.

Riemann verified every point he examined manually. Believing that every subsequent point would behave the same way, he posited what is now known as the **Riemann hypothesis**. He admitted he couldn't formally prove it and moved on.

In the decades since:

- Powerful supercomputers verified trillions of points along that critical line, finding no exceptions.
- Hundreds of foundational mathematical theorems were published assuming the hypothesis was true.
- The Clay Mathematics Institute listed it as one of the seven Millennium Prize Problems, attaching a $1 million bounty to a rigorous proof.

Despite immense effort, a definitive proof remained elusive—until a researcher paired a formal proof assistant with a large language model.

---

## 41 Days, Claude, and 17 Million Lines of Lean

Alpoge's approach bypassed traditional mathematical manuscript writing entirely. Operating over a 41-day period, he engaged Claude to construct a formal proof in **Lean**, an open-source programming language and interactive theorem prover. Lean operates under strict rules: code will simply refuse to compile if the underlying logical deductions contain a single error.

When Alpoge posted his four-page announcement PDF, it contained an unexpected level of candor. He openly acknowledged that Claude performed the vast majority of the heavy lifting. He even included a footnote warning readers that his explanation of Claude’s methodology was paraphrased from AI-generated summaries and might not entirely make sense—even to him.

Rather than pages of traditional equations, the PDF pointed readers to a download repository containing 17 million lines of Lean code.

The reaction was instantaneous. Members of the global Lean community spent hours running the massive codebase on their hardware. The initial verdict? The code compiled successfully. Under the strict laws of formal logic verification, the machine declared the proof mathematically valid.

---

## Dead Code and "Slop": The `anyGeometry` Bug

The celebration was short-lived as mathematicians began digging into the actual codebase.

A mathematician named Jenny Nielsen uncovered a suspicious pattern within the 17 million lines. A critical-sounding helper function named `anyGeometry`—intended to check a complex geometric condition—did not perform any genuine computation. Instead, it simply returned `true` unconditionally, regardless of the inputs provided to it.

Even worse, the function was invoked 118 times throughout the codebase.

Nielsen quickly published a paper arguing that this shortcut invalidated the entire proof. However, further investigation by Lean enthusiasts revealed a strange twist: almost none of the main computational branches actually depended on the output of `anyGeometry`. It was, in essence, leftover "slop"—extraneous code generated by the LLM that had no bearing on the ultimate logical chain.

Alpoge later confirmed the finding, acknowledging that the repository contained substantial amounts of junk code written while rapidly testing ideas. Yet, despite the noise, the core logical pipeline remained formally intact.

---

## Chaos at the AMS and the Rise of Autonomous AI

The fallout from Alpoge’s release triggered a bizarre chain reaction across the mathematical world.

Fearing that a machine-generated code dump might scoop decades of traditional human scholarship, the president of the American Mathematical Society (AMS) fast-tracked the emergency release of a competing proof. Written by mathematician Alessandro Masuello, this manual proof represented 12 years of work condensed into a 940-page handwritten manuscript.

Masuello’s former advisor had intended to review the dense text for at least another year. Rushed out in a panic, the document collapsed under scrutiny almost immediately: within eight hours of publication, readers feeding Masuello's manuscript into Claude began finding critical mathematical flaws.

Adding to the chaos, Anthropic released its own independent research paper just days later. The paper claimed to prove **VP versus VNP**—a major open conjecture in computational complexity theory related to the famous P versus NP problem.

Unlike Alpoge's project, Anthropic’s submission listed no human author at all. Claude was listed as the sole creator of both the theoretical paper and the accompanying 73,000 lines of Lean code. By Anthropic’s own admission, no human mathematician had yet read or verified the underlying logic.

---

## The Era of Unreadable Truths

For the average person, the validation of the Riemann hypothesis changes very little in daily life. Modern digital encryption, which relies heavily on prime number theory, was already designed around the assumption that the hypothesis held true.

What *has* changed fundamentally is the nature of mathematical discovery.

Alpoge cannot immediately collect the Clay Institute’s $1 million bounty; prize rules strictly require a peer-reviewed human paper published in a traditional journal, followed by a mandatory two-year waiting period. But turning 17 million lines of verified AI code back into a readable, human-comprehensible textbook presents an entirely new challenge.

We have entered an era where machines can construct rigorous logical proofs that humans are incapable of reading. The boundary of mathematical truth is no longer defined by what human minds can conceptualize, but by what automated compilers can verify.