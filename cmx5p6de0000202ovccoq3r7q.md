---
title: "Laravel in Rust: Why Taylor Otwell Rewrote the World's Most Popular PHP Framework"
seoTitle: "Laravel in Rust: 18x Faster Performance, Features & Future"
seoDescription: "Discover Laravel rewritten in Rust by Taylor Otwell. Explore its claimed 18x performance boost, async architecture, type safety, benchmarks, and what it means for PHP developers."
datePublished: 2026-12-02T05:40:45.754Z
cuid: cmx5p6de0000202ovccoq3r7q
slug: laravel-in-rust-why-taylor-otwell-rewrote-the-world-s-most-popular-php-framework
cover: https://cdn.hashnode.com/uploads/covers/67aede0738c0c4fff22f37b2/f6e53d4b-e113-4b77-8c72-0f8587a41a5f.png
tags: laravel, web-development, php, rust, backend-development

---

Laravel, the reigning champion of PHP frameworks, has just taken a massive leap forward. Creator Taylor Otwell has launched an entirely new version of Laravel, rewritten from the ground up in Rust. According to internal benchmarks, the Rust incarnation runs a staggering **18 times faster** than its PHP counterpart.

For developers deeply invested in the PHP ecosystem, the immediate question is whether PHP is on its way out. The short answer is no. PHP Laravel isn't going anywhere, and both versions will be developed side by side. However, the introduction of a Rust-based alternative opens up fascinating possibilities, particularly for developers looking to maximize server efficiency or leverage the raw performance of systems programming without losing Laravel's signature developer experience.

## Why Rust? The AI Factor

Building an entire framework in a notoriously complex language like Rust is no small feat. Interestingly, Taylor Otwell didn't write it alone or even mostly by hand. The framework was built in just two months with heavy reliance on AI coding agents.

In fact, looking at the GitHub repository, an AI coding agent named **Amp** is the top contributor with over 1,800 commits, compared to Otwell's 553 (with Otwell listed as a co-author on the agent's work, and the very first commit co-authored by Claude).

This points to a broader shift in how software is being built. Rust has always been prized for speed and safety, but its strict compiler has traditionally made it difficult and time-consuming for humans to write. When AI agents write the bulk of the code, however, the Rust compiler acts as an ultimate safety net, catching mistakes long before code ever ships to production. Otwell emphasizes that this is not a blind port or "AI slop", every API and naming convention was meticulously reviewed by hand to ensure it naturally suits the Rust ecosystem.

## What Does Laravel in Rust Look Like?

If you are already familiar with Laravel, the Rust version will feel remarkably comfortable. The architectural conventions remain largely the same, though the underlying mechanics leverage Rust's unique strengths.

### 1\. Routes and Handlers

Routes look almost identical to what PHP developers use every day. You still define a `GET` request with a path and a handler. However, controllers are now simply referred to as *handlers* and take the form of plain functions.

### 2\. Strict Type Safety in Models

In PHP, the Eloquent ORM relies heavily on dynamic runtime behavior, leaving models relatively empty because Laravel reads database columns on the fly.

In Rust, type safety takes center stage. Every column is explicitly declared in the model along with its data type. If your code accidentally compares a chirp's author ID (a number) with a piece of text, the application simply won't compile. You catch the bug on your local machine rather than discovering it via a user error in production.

### 3\. Bulletproof Form Handling

Forms follow a similar strict paradigm. A form must explicitly list every field it accepts and define who is authorized to submit it. If a user tries to inject an unauthorized extra field such as `is_admin`into the request, it is automatically discarded before ever touching the database. In PHP, developers had to manually maintain strict lists of fillable fields to prevent mass-assignment vulnerabilities.

## The Power of Async and Performance

One of the most profound differences between the two versions lies in how they handle concurrency.

PHP operates synchronously each worker handles one request at a time, sitting idle while waiting for database queries or external API responses to resolve. Laravel in Rust, by contrast, embraces asynchronous programming.

Using the `await` keyword, Rust marks spots where the code pauses for I/O operations. While waiting, the server process immediately pivots to handle the next incoming request. This unlocks capabilities previously difficult or impossible in traditional PHP:

- Pushing heavy work into the background and sending an immediate HTTP response **without needing a message queue**.
- Firing off two concurrent HTTP requests and instantly returning whichever one finishes first.

### Putting It to the Test

To measure real-world performance, the Laravel team built a micro-API (a simple Twitter-style app called "chirps") across six different frameworks. Running on a single CPU core, each framework was subjected to escalating traffic over a 20-minute window.

- **Laravel Rust:** Handled over **1,700 requests per second** at peak traffic while utilizing just **4% of the CPU**.
- **Laravel PHP:** Handled **97 requests per second** while utilizing **52% of the CPU** (even with PHP's high-performance memory-cached setup).

While normal day-to-day traffic yields similar response times between the two, the efficiency gap is immense. The Rust version can absorb vastly higher traffic loads on the exact same server hardware, drastically reducing infrastructure costs at scale.

## Trade-Offs and Getting Started

Of course, migrating to Rust comes with its own set of compromises.

- **Build Times:** Because PHP is interpreted, changes are instant. Rust requires compilation, meaning a fresh build on a server takes around 3 minutes (though incremental local builds on a modern MacBook take about a second).
- **Ecosystem Shifts:** Familiar tools like Blade (Laravel's HTML templating engine) are absent. Frontends must be built using modern decoupled stacks like React, Vue, or Svelte.
- **Database Migrations:** Currently, migrations are strictly forward-only, meaning rollbacks are not yet supported.

Currently in beta with a stable release targeted in 6 to 8 weeks, Laravel in Rust is free and MIT-licensed. Getting started is as simple as running Laravel's install script and initializing a new project with the Rust flag.

For developers perfectly happy with their current PHP stack, there is no urgent need to migrate. But for teams scaling high-traffic infrastructure, or developers who have always loved Laravel's elegant conventions but wanted the sheer power of Rust, it is an exciting new frontier worth exploring.