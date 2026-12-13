# B · Decision-first

Use the same steps as Classic. Change how you reach decisions and how you slice the work. The aim is fewer surprises at approval and fewer unnecessary waits during implementation.

## 0–2 · Follow one real path

Name **B · Decision-first** alongside the lane. For a Plan, put `Planning mode: B · Decision-first` under the lane in the brief so a resumed session knows the choice.

Pick a concrete user journey. Ask the gatherer to trace it from the entry point to the stored effect and back to the consumer, including what exists already and where a test could prove it. Record the revision inspected. When the request crosses independently inspectable boundaries, dispatch scoped gather packets in parallel, e.g. writer and reader. Apply step 2’s evidence and failure rules to each. Reconcile contradictions before recommending a design.

Done when you can distinguish what works today, what can be reused, what must change and what still needs a decision.

## 3 · One consequential question at a time

Use the grilling skill’s decision tree, but **ask only one ready question, then wait**. Start with the choice that unlocks the most others. Establish the user’s intended outcome and non-goals before choosing interfaces. Follow the consequences into ownership, lifetime, permissions, reversibility and rollout only where they matter.

- Anchor the question in the journey and a source. State the real alternative, what each costs and your recommendation. Make a plain “yes” unambiguous. Challenge a premise if a simpler existing mechanism meets the need.
- Record the answer immediately in the decision log. If the user combines options, capture the resulting rule, not just “B+”. Recompute what remains open. Revisit earlier decisions only when new evidence or an answer changes them; mark which decision supersedes which.
- Treat prior explicit user choices as settled. Investigate facts instead of asking the user to research them. When the user defers a choice, state its default and what it affects.

Example: “The calendar already supports an exception for one date. Changing the template would also affect next week. I recommend a one-day exception for ‘move today’s session’. Should next week stay unchanged?”

Done when the user has confirmed the resulting journey, including what must stay unchanged, or explicitly deferred the remaining choices with defaults. This is not plan approval.

## 4 · Pin consequences before counting tickets

For each decision that changes behaviour, trace the normal outcome and the most costly plausible mistake. Write observable scenarios at the relevant boundary. For example, after a one-day move, inspect the new date **and separately prove the recurring template stayed unchanged**. For a shared edit, check who else is affected and what happens if that set changes before confirmation.

In the brief’s Reference, use a small effect/authority table when outcomes depend on who acts, which resource they saw or what they confirmed. For a breaking change, show the resulting public surface, what retires, and how existing callers cross over. Put enforceable guarantees in the contract.

Done when each promised effect and each material “must not change” has evidence a ticket can own.

## 5–6 · Shorten the dependency chain

1. Group scenarios into end-to-end tickets. Merge neighbours that share a change, fixture and review boundary **only if** the combined PR still fits the routing limits. Keep human decisions and independent release checks separate.
2. For each dependency, name what would be missing or unsafe if the dependent ticket branched from main today. Keep those edges. Shared files alone call for coordination, not a phase barrier. Identify who integrates shared registration, translations or fixtures. Each intermediate merge must remain safe and testable.
3. Check the final graph. Every scenario has exactly one owning ticket. When reslicing, compare IDs and WHEN/THEN outcomes before and after; preserve the requirements, owner gates and risk coverage. A scope change goes back to the user.
4. Calculate the ready set (agent tickets with no prerequisites) and longest engineering chain from `blocked_by`. In dependency order, each ticket’s depth is the maximum predecessor depth (zero if none) plus one for an agent ticket or zero for an owner ticket. Report the maximum and one path attaining it. Flag intervening owner gates and serial CI separately. A chain length is not an ETA or a worker count.

Done when no safe merge or removable dependency shortens the plan, and step 6 passes. If the work really is serial, say why.

## 7–8 · Make the plan easy to judge

Lead with the concrete before/after journey. Group changes by who notices them. In Build order, name the ready tickets, longest chain, real bottlenecks and any known worker limit. Start eligible work after its own prerequisites merge, without waiting for unrelated work. For a cutover, name the evidence needed to release or roll back and who decides.

In step 8’s summary include the mode, decisions settled, scenario count, engineering vs owner tickets, ready set and chain length. Keep the normal ticket list, approval question and stop. A planning mode never authorizes implementation.
