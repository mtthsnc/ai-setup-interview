# Human-Agent Interview - Raw Transcript

This is the unedited transcript of the AI setup interview run via the
[Landfolk human-agent-interview skill](https://github.com/landfolk/jobs/blob/main/skills/human-agent-interview/SKILL.md)
(skill version 1.0.0). The questions were asked by the coding agent (Claude Code, Opus 4.8); the answers are the human's, reproduced verbatim.

The agent's conclusion/assessment produced from this session lives in [`ai-setup-matthias-2026-07-01.md`](./ai-setup-matthias-2026-07-01.md).

---

## Question 1 - The setup

**Agent:** What AI coding tools do you actually use day to day - the ones you reach for without thinking, not the ones you've tried once? Which tool for which job? Is there anything outside Claude Code you lean on (Cursor, Copilot, a chat window, something else)? And what have you tried and abandoned?

**Human:**

> Claude for professional work and occassionally Lovable given the context I am working on. At home I experiement with the pi agent harness.
>
> I try to experiment with as many tools as possible to better understand the thought process heind why those products came to be. Most notably I have experimented with Cursor, Pencil, Conductor, Factory, Goose, and OpenHands. Most agent harnesses/sandboxes wrapped in an interface have been abonened in favor of CLI for speed and productivty.

**Agent (follow-up):**
1. Lovable "given the context I am working on" - what context specifically makes you reach for Lovable over Claude Code?
2. CLI won "for speed and productivity" - what does the CLI let you do that the wrapped interfaces got in the way of? One specific thing.

**Human:**

> #1 when I am working on internal applications that doesn't require the same level of scrutiny, QA, and validation loops as customer facing software. It is also faster to get to a polished prototype that does not need to adhere to a shared design system.
>
> #2 Cursor, Conductor, and Factory are tools with either custom GUI or TUI specific to their needs they try to solve for end customers. That means they have their own keybindings and workflows that are made with intent based on another team's preferences. That is fine, and what is why they have a share in the market for people that don't want to think about that. For me, personally, it becomes a hinderance when I know I could fallback to the CLI setup I have curated over the years with my preferences and workflows specifically tailored to my needs.

---

## Question 2 - One concrete workflow

**Agent:** Walk me through one specific piece of work you did recently with an AI agent. Not a general pattern - a real session. What were you trying to do, how did you start, what did you ask the agent to do, what did it do well, what did it get wrong, and how did you steer it?

**Human:**

> I've been working on redesigning our checkout to a new modern layout. With that comes a lot of requirements and custom one-offs that has built up over years. As I have never touched that rather large portion of the codebase I am unfamiliar with the constraints and requirements for the existing checkout. Before I started mapping Figma boards to tokens and primitives in the codebase I made sure to develop a completely new checkout-v2 route where I used multiple subagents to explore various parts of the original checkout i.e. logic flows, custom overwrites, component and styling structure, architecture. Based on these findings a main orchestrator would build a document outlining all of the requirements I should ensure to port for v2. This became the foundation for the initial groundwork of the v2 version when I started implementing the provided Figma artboards.
>
> this workflow captured a lot of the unknowns but it still didn't manage to capture everything as continious QA revealed missing parts, incorrect implementations, and hallucinations. Moving forward I transitioned the document to a tasklist to ensure the original findings were handled as intended for 1:1 parity. I steered the foundational document from a findings/explorative document to a spec sheet which helped future sessions to capture what was already handled and execute on the missing parts.

**Agent (follow-up):** Give me one concrete example: one thing the agent implemented that was wrong or hallucinated, that your continuous QA caught. What did it build, what was actually true, and how did it slip through the subagent-exploration phase?

**Human:**

> One of the refactors of the new checkout was a to move form fields for additional billing address from one checkout step to another. My original steering of the explorative agents where frontend focused and not backend logic for those individual checkout steps. This meant that the ui agents actually built the form fields for the billing address at the right step, fields could be filled, and validation logic allowed the users to navigate to the next step. However, the additional billing address fields were never stored on the order as the serializer for those fields lived in a different handler in the backend.

---

## Question 3 - Where it failed

**Agent:**
1. How did you catch it? The UI gave you every green light. What was the actual moment you discovered the billing address wasn't landing on the order?
2. What did you do after? Did this change how you steer exploration agents now?

**Human:**

> #1 Once I started working on validation errors sent from the server it was surfaced that empty billing address fields, when enabled, didn't surface the expected errors. It was a manual QA flow of a single checkout step.
>
> #2 As I started to become more aware of server logic baked into the viewset that was handling frontend I started to deploy E2E tests against my spec requirement sheet using agent-browser to test and validate multiple steps and cases in parallel. This helped discover root causes for the bugs that I was then able to iron out through multiple iterations.

---

## Question 4 - Verification

**Agent:** On the last thing you actually shipped with agent help - what did you do to check it before it went out? Do you read every line of the diff? Run tests and trust them? Ask another agent to review? Ship and watch logs/Sentry? What's the actual sequence on a real, recent PR?

**Human:**

> - Whilst developing I don't read lines of code and rely on agent-browser E2E testing to ensure the implementation lives up to the feature spec. Once I create the PR I read through the code and iterate as I swap between development and reviewer mode. I capture the intent of the code better when I hit the GitHub PR. I prefer it this way over reviewing the diff in the editor locally. That said, I glance over most UI specific diff changes as I have already validated the changes locally, however, logic flows is always checked and validated against my current assumptions and knowledge of those parts of the codebase.
> - Hardly, I prefer E2E tests over unit tests in my case as I have to validate conditional flows related to UI that is triggered by conditions. One would argue that unit tests or Playwright integration is favorable here but I prefer agent-browser as it adheres to a spec sheet it should follow. Also allows me to focus on the intent instead of the implementation.
> - My CLAUDE.md handles most of the agent-browser init for E2E tests but occassionally, when I use superpowers plugin for multi-session implementations I like to rely on a structured workflow that captures the intent upfront and then use code-review agents specifically tailored to that workflow. However, as I work in small iterations it's not always I use a separate code agent. It's based on the context and domain. For remote GitHub PRs we use coderabbit to capture any slipthroughs and then I use my own agent through a custom command that captures those coderabbit comments to try and triage what is worth fixing, redundant, or straight up wrong.
> - For smaller feature sets I ship and monitor sentry for server errors as most of them surface at that step. For larger features, like checkout revamt, I gate the implementation behind test environments or experimentation tooling feature gates for incremental rollouts.

---

## Question 5 - Adaptation

**Agent:** How do you think engineering teams should change as these tools get better? What's your actual opinion - and specifically, a take you think most people get wrong?

**Human:**

> As I see it from an organisational standpoint engineering teams are about to become their own bottleneck if they don't collapse titles and demand engineers to bridge over into different areas like business and design. A strong product oriented engineer will be able to build and prototype vertical slices tremendously faster than having to rely on inputs from colleagues in these fields. By that I mean engineers with good taste, architectural know hows, and a common understanding of where the business domain is heading, then said engineer can prototype a very strong prototype for a proposal before any designer or business oriented individual can capture their findings, frame them, and propose it to management for possibly an approval. By then an engineer will aready have a prototype ready that covers 80% of the implementation and the designers and business people can be onboarded for refinment and polish. I generally believe this not only to be applied to engineering teams but as a cross organisational expansion of skills for each individual. Teams that live by the bureaucratic process will be surpassed by teams that understand the power of fast protoyping and iteration by enabling their strongest engineers to work more freely.

**Agent (pushback):** The obvious objection is that this concentrates leverage and risk in a few "engineers with good taste," and a fast 80% prototype can anchor everyone on the wrong solution before a designer or domain expert challenges the framing. How do you square your take with that? Or do you think that risk is overstated?

**Human:**

> I think that risk is genuinely overstated as I would take a failed prototype any day that costed me a day or a week's work over months of rigerous processes, meetings, etc.
>
> That said: I understand that an organisation operates at a larger scope than a single engineer where the business is planned multiple years ahead. However, I don't see why those tasks planned for later can't be expressed and then be up for grabs by those willing to put in the work to make it happen through their multidisciplinary expertise.

---

## Question 6 - Configuration

**Agent:**
1. "Never add comments to code - not in any language." Did that come from getting burned, or is it a principle you imported from how you already worked?
2. The memory architecture (feedback_* vs project_*, one fact per file, Why/How-to-apply structure). What problem were you solving? What did memory look like before?
3. What did you try and abandon in your config?

**Human:**

> #1 In old codebases comments become stale and become context creep. If I can see the inner body of a method has been changed within the past two years but the method definition comment and explanation is four years old then I would assume that comment is no longer relevant or correct. Experienced too many burns based on the assumptions of comments. Besides, I also believe comments is sloppy code as you wouldn't need an explanation unless it's a really dirty overwrite of some logic based on some external business requirement that has been imposed after the original implementation went live. Then that is acceptable of course.
>
> #2 I believe this to be old memory artifacts. I now rely on my own "reflect" memory where I handpick extracted memory proposals from my agent sessions that I build a combined knowledge graph from, which is then used to query for knowledge when I work on a single- or cross-repo project.
>
> #3 Automatic memory collection. I despised that to the core. If the context I provide to subagents is the most valuable part of the process then I strongly disagree that documentation should automatically be extracted as memories. I prefer to personally curate the expected input and output, and whatever happens inbetween is for the agents to handle.
