---
layout: home

hero:
  name: "MonadicSharp.Framework"
  text: "Enterprise AI agent infrastructure for .NET 8, 10 and 11"
  tagline: "Failures, security violations, and persistence errors as first-class Result<T> values — never unhandled exceptions."
  actions:
    - theme: brand
      text: Get Started
      link: /getting-started
    - theme: alt
      text: Architecture
      link: /architecture
    - theme: alt
      text: GitHub
      link: https://github.com/Danny4897/MonadicSharp.Framework

features:
  - icon: 🤖
    title: Agents
    details: Core orchestration and pipeline management. Build multi-step AI workflows where every step returns Result<T> — no hidden exceptions, full composability.
    link: /packages/agents
    linkText: Explore Agents

  - icon: 🔐
    title: Security
    details: Prompt injection protection, secret masking, and trust boundary enforcement. Every security violation surfaces as a typed Error — never a thrown exception.
    link: /packages/security
    linkText: Explore Security

  - icon: 📡
    title: Telemetry
    details: OpenTelemetry integration that understands Result<T>. Trace agent pipelines, capture failure paths, and export spans without modifying your business logic.
    link: /packages/telemetry
    linkText: Explore Telemetry

  - icon: 🌐
    title: Http
    details: Typed HTTP client with automatic retry logic and circuit breaker patterns. Network failures become Result<NetworkError> — catch them where they make sense.
    link: /packages/http
    linkText: Explore Http

  - icon: 🗄️
    title: Persistence
    details: Entity Framework Core 8, 10 and 11 repository pattern aligned with Railway-Oriented Programming. Database errors are explicit, not surprise exceptions at runtime.
    link: /packages/persistence
    linkText: Explore Persistence

  - icon: ⚡
    title: Caching
    details: Result-aware caching layer. Cache hits and misses compose with your existing pipelines — no boilerplate, no swallowed errors.
    link: /packages/caching
    linkText: Explore Caching
---

<div class="vp-doc" style="max-width: 1152px; margin: 0 auto; padding: 0 clamp(24px, 5vw, 64px) 48px;">

## What's new in v1.1.0

- Adds .NET 10 and .NET 11 targets while retaining .NET 8. The .NET SDK used to build the repository is now 11.0.100.
- Aligns Entity Framework Core and Microsoft.Extensions dependencies with their .NET targets. `MonadicSharp.Agents` now uses MonadicSharp 1.6.0 and MonadicSharp.AI 1.2.0.
- Tests persistence with SQLite in-memory to cover relational transactions and verify what is persisted independently of EF change tracking.

[GitHub release](https://github.com/Danny4897/MonadicSharp.Framework/releases/tag/v1.1.0) · [NuGet](https://www.nuget.org/packages/MonadicSharp.Framework/1.1.0) · [MonadicSharp Core](https://danny4897.github.io/MonadicSharp/)

</div>
