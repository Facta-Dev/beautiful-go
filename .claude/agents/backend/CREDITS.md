# Credits

The `robustness-reviewer` agent in this directory is a Facta-Dev customization of
the ei2 `aap-robustness` package
(https://facta.dev/products/ei2, repository library `templates/ei2/agents/packages/aap-robustness`),
methodology "Agentic Architectural Patterns, Ch. 7 — Robustness and Fault Tolerance",
MIT licensed, Copyright (c) 2026 Facta Knowledge Database.

The adaptation keeps the source methodology — failure modes bounded at contained /
observable / recoverable boundaries, the robustness maturity ladder, the four
integration tiers, and the pattern set it reviews against (Watchdog Timeout,
Adaptive Retry, Incremental Checkpointing, Auto-Healing resumption,
Rate-Limited Invocation, Execution Envelope Isolation, fallback degradation, and the
causal-trail observability pass). It re-anchors every example, citation, and output
shape to this pack: the `<app>` Go backend vocabulary (`cmd/api` and `cmd/worker`,
feature slices with consumer-defined ports, pgx/sqlc, River, go-redis, `httpx`), the
playbook sections the pack implements (PLAYBOOK_GOLANG §5, §7, §10, §12;
PLAYBOOK_BACKEND §5, §6; PLAYBOOK_SECURITY §7, §14), and the pack's
severity-prefixed `file:line` review report with the smallest fix. It drops the ei2
package plumbing (`/ei2-agents:*` commands, the strategist router, the guardrail
block about publishing and business-strategy framing) and the multi-agent
coordination patterns that do not apply to a single service's robustness. The ei2
`gar-component-spine` package informed the bounded-failure framing (contained /
observable / recoverable).

Upstream license (MIT):

> Permission is hereby granted, free of charge, to any person obtaining a
> copy of this software and associated documentation files (the "Software"),
> to deal in the Software without restriction, including without limitation
> the rights to use, copy, modify, merge, publish, distribute, sublicense,
> and/or sell copies of the Software, and to permit persons to whom the
> Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in
> all copies or substantial portions of the Software.
