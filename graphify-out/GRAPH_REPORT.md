# Graph Report - Vibe-Security-Skill  (2026-12-11)

## Corpus Check
- 5 files · ~2,245 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 1 file(s) not represented in the graph (top: (none) 1)

## Summary
- 56 nodes · 54 edges · 6 communities (5 shown, 1 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `7dda8971`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Standard Checks
- Vibe Security Audit Skill
- Production Readiness Checks
- Vibe Security Audit
- Critical Checks

## God Nodes (most connected - your core abstractions)
1. `Standard Checks` - 16 edges
2. `Production Readiness Checks` - 11 edges
3. `Vibe Security Audit Skill` - 7 edges
4. `Critical Checks` - 6 edges
5. `Vibe Security Audit` - 5 edges
6. `What It Does` - 4 edges
7. `Step 3: Score and Report` - 3 edges
8. `Output` - 2 edges
9. `🚨 Critical Checks (5 checks)` - 1 edges
10. `🔍 Standard Checks (15 checks)` - 1 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities (6 total, 1 thin omitted)

### Community 0 - "Standard Checks"
Cohesion: 0.12
Nodes (16): 10. Row Level Security (Severity: 9/10, Fix: 10 min), 12. Open Redirects (Severity: 6/10, Fix: 5 min), 13. Storage Bucket Permissions (Severity: 8/10, Fix: 10 min), 14. Debug Statements (Severity: 5/10, Fix: 5 min), 15. Webhook Verification (Severity: 8/10, Fix: 5 min), 16. Server-Side Permission Checks (Severity: 8/10, Fix: 10 min), 17. Dependency Vulnerabilities (Severity: 7/10, Fix: 5 min), 18. Password Reset Security (Severity: 7/10, Fix: 10 min) (+8 more)

### Community 1 - "Vibe Security Audit Skill"
Cohesion: 0.17
Nodes (11): Author, 🚨 Critical Checks (5 checks), Installation, License, Output, 🚀 Production Readiness Checks (10 checks), Severity Scale, 🔍 Standard Checks (15 checks) (+3 more)

### Community 2 - "Production Readiness Checks"
Cohesion: 0.18
Nodes (11): 21. Consistent API Protection (Severity: 7/10, Fix: 15 min), 22. AI Cost Controls (Severity: 8/10, Fix: 10 min), 23. Email Infrastructure (Severity: 5/10, Fix: 15 min), 24. Account Deletion / GDPR (Severity: 6/10, Fix: 30 min), 25. Backup Strategy (Severity: 6/10, Fix: 15 min), 26. Secret Rotation (Severity: 5/10, Fix: 15 min), 27. DDoS Protection (Severity: 6/10, Fix: 10 min), 28. Upload Size Limits (Severity: 6/10, Fix: 5 min) (+3 more)

### Community 3 - "Vibe Security Audit"
Cohesion: 0.29
Nodes (7): Contents, Output Format, Severity Scale, Step 1: Detect Tech Stack, Step 2: Run Audit, Step 3: Score and Report, Vibe Security Audit

### Community 4 - "Critical Checks"
Cohesion: 0.33
Nodes (6): 11. CORS Misconfiguration (Severity: 8/10, Fix: 2 min), 1. Secrets Exposure (Severity: 10/10, Fix: 2 min), 3. Custom Auth (Severity: 9/10, Fix: 15 min), 5. Injection / Unsanitized Input (Severity: 10/10, Fix: 5 min), 6. Gitignore Coverage (Severity: 8/10, Fix: 1 min), Critical Checks

## Knowledge Gaps
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Standard Checks` connect `Standard Checks` to `SKILL.md`?**
  _High betweenness centrality (0.354) - this node is a cross-community bridge._
- **Should `Standard Checks` be split into smaller, more focused modules?**
  _Cohesion score 0.125 - nodes in this community are weakly interconnected._
- **Why does `Production Readiness Checks` connect `Production Readiness Checks` to `SKILL.md`?**
  _High betweenness centrality (0.253) - this node is a cross-community bridge._
- **Why does `Vibe Security Audit` connect `Vibe Security Audit` to `SKILL.md`?**
  _High betweenness centrality (0.158) - this node is a cross-community bridge._