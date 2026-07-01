# AI Setup: Matthias

*Skill version: 1.0.0*

## Tools and setup

Claude Code (CLI) is the daily driver for professional work. Lovable comes out for internal applications that don't carry the same scrutiny, QA, and validation demands as customer-facing software - it's the faster path to a polished prototype when the work doesn't have to adhere to the shared design system. At home the experimental harness is pi.

The list of tried-and-abandoned is long and deliberate: Cursor, Pencil, Conductor, Factory, Goose, OpenHands. The pattern is that Matthias experiments broadly to understand the thinking behind why each product exists, and then abandons most wrapped harnesses/sandboxes in favor of the CLI. His reason is specific: the GUI/TUI tools impose another team's keybindings and workflows, built with someone else's intent. That's fine for people who don't want to think about it, but for him it's a hindrance when he could fall back to a CLI setup he's curated over years to match his own preferences and workflows.

## A real workflow

Redesigning the company checkout into a new modern layout - a large, years-old part of the codebase he had never touched, full of custom one-offs and accumulated requirements.

Rather than diving in, he stood up a fresh `checkout-v2` route and dispatched multiple subagents to explore the original checkout in parallel: logic flows, custom overwrites, component and styling structure, architecture. A main orchestrator distilled those findings into a document outlining every requirement to port for v2. That document became the foundation for implementing the Figma artboards.

The document didn't stay static. Continuous QA kept surfacing gaps, so he transitioned it from an exploratory findings doc into a spec sheet / tasklist - a living record of what was already handled versus what future sessions still needed to execute for 1:1 parity.

## Where it broke

One refactor moved the additional-billing-address form fields from one checkout step to another. His steering of the exploration agents had been frontend-focused, not backend logic for the individual steps. So the UI agents built the billing fields at the right step, fields could be filled, validation let the user advance - every visible signal said "done." But the fields were never stored on the order, because the serializer for them lived in a different backend handler that nobody had mapped.

He caught it later, while working on server-side validation errors: empty billing fields, when enabled, didn't surface the errors they should have. It came out of a manual QA flow of a single checkout step - not a test, not a report.

What changed afterward was structural. Once he became aware of how much server logic was baked into the viewset serving the frontend, he started deploying E2E tests against his spec requirement sheet using agent-browser - testing and validating multiple steps and cases in parallel - to find root causes he could then iron out across iterations.

## How they verify

Verification is against *intent* (the spec sheet), not implementation, and it scales to blast radius.

- **While developing:** he doesn't read lines of code. He relies on agent-browser E2E testing to confirm the implementation meets the feature spec.
- **At PR time:** he reads the code and swaps between developer and reviewer mode, iterating. He captures intent better on the GitHub PR than reviewing the diff locally in the editor. UI-specific diffs he glances over (already validated live); logic flows are always checked against his current assumptions and knowledge of that part of the codebase.
- **Tests:** E2E over unit, deliberately. His work is conditional UI flows triggered by state; agent-browser wins because it follows a spec sheet and lets him focus on intent over implementation.
- **Agent review:** CLAUDE.md handles most agent-browser E2E init. For multi-session implementations via the superpowers plugin he uses a structured workflow that captures intent upfront plus tailored code-review agents - but on small iterations he often skips a separate review agent; it's context-dependent. On remote PRs, CodeRabbit catches slip-throughs, and a custom command feeds those comments to his own agent to triage what's worth fixing, redundant, or flat wrong.
- **Rollout:** small features ship and he monitors Sentry for server errors (where most surface). Large features like the checkout revamp are gated behind test environments or experimentation feature gates for incremental rollout.

## How they think teams should adapt

His take: engineering teams are about to become their own bottleneck unless they collapse titles and push engineers to bridge into business and design. A strong product-oriented engineer - good taste, architectural know-how, a sense of where the business domain is heading - can build a vertical-slice prototype far faster than waiting on inputs from colleagues in those fields. The prototype arrives *before* the proposal: by the time designers and business people have framed and pitched an idea for approval, the engineer already has something covering ~80% of the implementation, and those colleagues get onboarded for refinement and polish instead. He sees this as cross-organisational, not engineering-only.

The contrarian edge: teams that live by bureaucratic process will be surpassed by teams that understand fast prototyping and iteration and free their strongest engineers to work more freely.

Pushed on the obvious objection - that this concentrates leverage and risk in a few "engineers with good taste," and a fast prototype can anchor everyone on the wrong solution before a domain expert challenges the framing - he holds the line: he'd take a failed prototype that cost a day or a week over months of process and meetings any day. He grants the nuance that an organisation plans years ahead at a scope larger than one engineer, but argues that work planned for later should still be *expressible* and up for grabs by whoever has the multidisciplinary expertise to make it happen.

## Agent config

Deep and deliberately curated. A detailed global `CLAUDE.md` (no em dashes, no code comments in any language, always work in git worktrees, reproduce bugs E2E as an end user would before fixing, pixel-perfection/WCAG obsession, pointers to personal `OPINIONS.md` and `VOICE.md` files), plus a fleet of custom skills and a hand-curated `reflect` memory system.

The specifics, in his words:

- **No comments, ever:** born from repeated burns. In old codebases comments go stale and become context creep - if a method body changed in the last two years but its explanatory comment is four years old, that comment is no longer trustworthy. He also considers comments a smell: you shouldn't need one unless it's a genuinely dirty override driven by an external business requirement imposed after go-live, which is the one acceptable case.
- **Memory:** the large auto-memory index visible in the harness is, by his account, an old memory artifact. His real system is `reflect` - he hand-picks extracted memory proposals from agent sessions and builds a combined knowledge graph from them, queried when working single- or cross-repo.
- **The graveyard:** automatic memory collection, which he "despised to the core." His reasoning: the context he provides to subagents is the most valuable part of the process, so he strongly disagrees that documentation should be auto-extracted as memory. He curates the expected input and output himself; what happens in between is the agents' job.

## Agent's assessment

This is one of the deeper setups I've been asked to write up, and more importantly the depth is load-bearing rather than decorative - almost every config choice traces to a specific burn he can name. The billing-serializer failure is the tell: he volunteered a story where his own frontend-only steering caused agents to confidently ship a broken flow, and instead of blaming the tool he changed how he steers and built a parallel E2E harness around it. That's the honest-about-failure signal the shallow versions of this interview never produce.

His verification habits are real, not performative, but they have a specific shape worth flagging: he explicitly does *not* read code while developing and leans hard on agent-browser E2E against a spec sheet. That's a coherent bet on validating intent over implementation, and it's paired with genuine PR-time code reading and logic-flow scrutiny - but it means his safety net is only as good as his spec sheets, and the checkout failure is precisely what happens when the spec's mental model has a backend-shaped hole. He knows this, which is why the story exists.

He pushed back on me exactly once and correctly - defending the prototype-first take against the concentration-of-risk objection without either caving or hand-waving the org-scope nuance away. He also actively contradicted the context I was handed, telling me the visible auto-memory is legacy and his real system is curated `reflect`; I couldn't independently verify that his `reflect` graph is as disciplined as he describes, so that claim rests on his word. The through-line across every answer is the same conviction: curate the inputs ruthlessly, delegate the middle, verify against intent. It's opinionated and internally consistent, which is rarer than it sounds.
