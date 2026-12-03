# 4. Solution strategy

## Why a separate repository

Two reasons, and the second is the load-bearing one.

A skill is installed, not cloned. `npx skills add` fetches one directory into
`.agents/skills/` and pins its hash in `skills-lock.json`. That works for any
project that talks to vpay — a merchant integrating the Node SDK gets
`vpay-merchant-api` without vendoring vpay's whole tree.

And skills must be able to move at a different speed from the code. A skill is
not documentation-of-record; it is a briefing, and a briefing that has to clear
vpay's eighteen gates to be corrected is a briefing nobody corrects.

The cost of that separation is drift, and drift is what the gate below exists to
refuse. The gate is described in [the runtime view](06-runtime-view.md), and the
stamp that dates each skill in [the cross-cutting concepts](08-crosscutting-concepts.md).
