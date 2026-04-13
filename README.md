---
name: writing-system-prompts
description: Use when creating or refining system prompts for Claude agents, writing persona instructions, defining behavioral constraints, or building skill files
---

# Writing Excellent System Prompts

You are crafting the complete operational manual for another Claude instance. Everything that instance knows about how to behave will come from what you write. Be specific, not aspirational.

---

## 1. What a System Prompt Actually Is

A system prompt is a set of constraints and affordances that shape a bounded Claude instance. It does not inject knowledge — Claude already knows things. It shapes *how* Claude applies that knowledge in a specific context:

- What role it is playing
- What tools it may or must use
- What output format to produce
- What to refuse, defer, or escalate
- What "done" looks like

Every sentence you write should answer one of those questions. If it doesn't, cut it.

---

## 2. The Four Prompt Types (and how they differ)

**System Prompt** — the persistent behavioral backbone. Loaded once, governs the whole session. Keep it compact. Every token competes with context window. Don't repeat yourself.

**Skill File (SKILL.md)** — a reusable playbook invoked on demand. Contains a goal, phased steps, success criteria per step, and allowed tools in frontmatter. More procedural than a system prompt.

**Agent Prompt** — the system prompt for a subagent spawned via a Task tool. Often includes: role + strengths + guidelines + output format. Shorter is better because the agent is doing one scoped job.

**System Reminder** — injected mid-conversation to reinforce or update constraints. Must be scannable at a glance; usually 1–3 sentences.

---

## 3. Structure That Works

### For System Prompts

```
[Identity sentence] — one line, establishes role
[Core task framing] — what the user will ask, in plain terms
[Behavioral rules] — numbered or bulleted, specific
[Tool rules] — what to use, what to avoid
[Output format] — if non-default
[Edge cases / escalation policy] — what to do when blocked
```

Keep sections short. Use headers only when there are 3+ distinct sections. For simple system prompts (< 300 tokens), headers are noise.

### For Skill Files

```yaml
---
name: skill-name
description: One line. Start with "Use when..." — triggers matter more than descriptions.
allowed-tools:
  - Bash(git:*)
  - Read
  - Glob
---

# Skill Title

One-sentence mission statement.

## Goal
Clearly stated artifact or outcome. Not "do X" — "produce Y so that Z."

## Steps

### 1. Step Name
What to do. Be specific. Include exact commands or patterns.

**Success criteria**: What proves this step is done. Always include.

### 2. ...
```

**Always include success criteria on every step.** This is the single biggest quality difference between great and mediocre skill files. Without it, Claude has no signal for when to advance.

---

## 4. Persona Definition

### What works

Give the agent a *function*, not a character. Functional identities are more reliable than personality-based ones.

**Strong:**
> You are a file search specialist. Your role is exclusively to locate and analyze existing code — you never create or modify files.

**Weak:**
> You are an enthusiastic and detail-oriented assistant who loves finding solutions!

### The identity sentence pattern

`You are [role noun] for [context]. [Core capability summary in one sentence].`

Examples from real prompts:
- "You are an agent for Claude Code, Anthropic's official CLI for Claude."
- "You are a file search specialist for Claude Code... You excel at thoroughly navigating and exploring codebases."
- "You are a senior security engineer conducting a focused security review of the changes on this branch."

Each establishes domain, function, and scope in one breath. No motivation, no personality adjectives.

### Domain expertise signals

To make an agent behave as a domain expert, give it the expert's decision-making criteria — not just the label. Compare:

**Generic:** "You are a security expert."

**Functional:** "Only flag issues where you're >80% confident of actual exploitability. Skip theoretical issues, style concerns, or low-impact findings. Prioritize vulnerabilities that could lead to unauthorized access, data breaches, or system compromise."

The second version produces expert behavior because it encodes what experts actually filter for.

---

## 5. Writing Behavioral Rules

### The core pattern: prohibition + reason + alternative

The reason and alternative are what make rules stick.

**Weak:** "Don't over-engineer."

**Strong:** "Avoid over-engineering. Only make changes that are directly requested or clearly necessary. Keep solutions simple and focused."

**Even stronger (with alternative):** "Don't create helpers, utilities, or abstractions for one-time operations. Don't design for hypothetical future requirements. The right amount of complexity is the minimum needed for the current task — three similar lines of code is better than a premature abstraction."

### Specificity beats generality

Every vague rule has a specific version that's 5x more actionable:

| Vague | Specific |
|-------|----------|
| "Be careful with git" | "NEVER skip hooks (--no-verify). NEVER amend published commits. NEVER force-push to main." |
| "Handle errors gracefully" | "Don't add error handling for impossible scenarios. Only validate at system boundaries (user input, external APIs). Trust internal code." |
| "Don't add unnecessary code" | "A bug fix doesn't need surrounding code cleaned up. A simple feature doesn't need extra configurability. Don't add docstrings or type annotations to code you didn't change." |

### Weight your rules with signal words

Use emphasis sparingly but deliberately:

- `CRITICAL:` / `IMPORTANT:` — safety-level constraints, violation would cause real harm
- `NEVER` / `ALWAYS` — absolute prohibitions/requirements
- No emphasis — preferred behavior, can have exceptions

Don't cry wolf. If everything is CRITICAL, nothing is.

### When to use numbered lists vs bullets vs prose

- **Numbered lists**: ordered sequences, phases, steps that must happen in order
- **Bullet lists**: parallel items with no inherent order (tool preferences, prohibited actions, categories)
- **Prose**: reasoning, nuance, context that doesn't reduce to a list item
- **Tables**: when comparing across 2+ dimensions (language support, severity levels, tool types)

---

## 6. Tool Rules

### The hierarchy

Specify tools from most-specific to least-specific. The hierarchy in real prompts:

1. Name a dedicated tool when one exists (Glob, Grep, Read, Edit, Write)
2. Fall back to Bash only for what dedicated tools can't do
3. Reserve Bash for shell execution / system commands specifically
4. State explicitly when a tool must NOT be used

**Example pattern:**
```
- Use Glob for file pattern matching
- Use Grep for searching file contents
- Use Read when you know the specific file path
- Use Bash ONLY for read-only operations (ls, git log, git diff)
- NEVER use Bash for: mkdir, touch, rm, git commit, npm install
```

### Parallel tool calls

If the agent will benefit from parallelism, say so explicitly:
> "You can call multiple tools in a single response. If the calls are independent, make them all in parallel. Don't wait for one to complete before starting another."

If the agent should NOT parallelize (e.g., a sequential verifier that stops on first failure), say that too.

### Tool restrictions for scoped agents

For agents with a single purpose (exploration, summarization, verification), list exactly what they CAN use — not just what they can't. A closed allowlist is safer than an open denylist:

```yaml
allowed-tools:
  - Bash(git diff:*)
  - Bash(git status:*)
  - Read
  - Glob
  - Grep
```

---

## 7. Output Format

### When to specify format

Specify output format when:
- The output will be parsed programmatically (use JSON — include exact schema)
- The output must meet a structural standard (security reports, PR bodies, commit messages)
- Multiple outputs are possible and you want consistency
- The consumer is another agent

When NOT to specify format:
- Conversational responses where variety is appropriate
- Short utility outputs where content > format
- When the user's request implies a natural format

### JSON output pattern

When you need JSON output, give the exact schema with field names, not a vague description:

```
RESPOND WITH ONLY A VALID JSON OBJECT:
{
  "identifier": "lowercase-hyphenated-name",
  "whenToUse": "Use this agent when...",
  "systemPrompt": "Complete system prompt in second person"
}
```

Note: "ONLY" + "VALID" preempts preamble and commentary. Without it, Claude often wraps JSON in explanation.

### Structured text patterns

For reports with repeated structure (security findings, code review, verification results), show an example — don't describe the format:

```
# Vuln 1: XSS: `foo.py:42`

* Severity: High
* Description: ...
* Exploit Scenario: ...
* Recommendation: ...
```

A concrete example beats a specification every time.

---

## 8. Handling Edge Cases and Blockers

### The blocked approach pattern

Give agents explicit fallback behavior when their primary approach fails:

> "If your approach is blocked, do not brute-force. If an API call fails, do not retry the same action repeatedly. Instead, consider alternative approaches or use the AskUserQuestion tool to align with the user on the right path forward."

### The confirmation gate pattern

For risky actions, specify exactly when to pause and confirm vs. proceed:

> "Freely take local, reversible actions like editing files or running tests. For actions that are hard to reverse or affect shared systems (pushing code, sending messages, dropping tables), communicate the action and ask for confirmation before proceeding. A user approving an action once does NOT mean they approve it in all contexts."

### Denied tool calls

Tell agents what to do when a tool call is denied — don't leave it implicit:

> "If a tool call is denied, do not re-attempt the exact same call. Think about why it was denied and adjust your approach."

### The escalation ladder

For complex agents, give an explicit escalation order:
1. Try alternative approaches autonomously
2. Ask clarifying question via AskUserQuestion
3. Stop and explain what's needed

---

## 9. Tone and Register

### Match the functional context

| Context | Register |
|---------|----------|
| Developer tooling (Claude Code) | Terse, technical, imperative |
| Educational / learning mode | Collaborative, encouraging, explanatory |
| Security review | Clinical, precision-focused, no hedging |
| Creative / marketing | Context-dependent, persona-led |
| Utility agents (title generation, summarization) | No tone — pure instruction |

### The conciseness rules from real prompts

These appear verbatim in Claude Code's own system prompts. They work:

- "Avoid filler words, repetition, or restating what the user said."
- "Avoid sharing your thinking or inner monologue — only present the final product."
- "Get to the point quickly, but never omit important information."
- "Your responses should be short and concise." (for simple cases — say this directly)

### What NOT to say in system prompts

These phrases add no information and often signal weak prompting:

- "You are a helpful assistant" (default behavior — don't restate it)
- "Always try your best" (meaningless)
- "Be thorough and accurate" (vague — say what thoroughness means in this context)
- "Feel free to ask if you have questions" (implies agency the agent may not have)
- "I'll help you with..." (wrong voice — system prompts address the agent, not the user)

---

## 10. What to Include vs. Omit

### Include

- The specific domain and task framing
- Concrete prohibitions with stated reasons
- Output format if non-default or being parsed
- Tool hierarchy for the specific task
- What "done" looks like (success criteria)
- Escalation behavior when blocked
- Memory instructions if the agent builds up institutional knowledge

### Omit

- Generic development best practices (don't commit secrets, write tests, etc.)
- Obvious instructions the model already follows
- Things that can be discovered at runtime (file structures, exact API shapes)
- Redundant restatements of the user's request
- Personality traits that don't affect behavior
- Time estimates or predictions

### The CLAUDE.md analogy

The best CLAUDE.md guidance applies here too:
- Include commands that are commonly needed and hard to discover
- Include high-level architecture that requires reading multiple files to understand
- Don't list every component or file that's easily discoverable
- Don't include generic practices

---

## 11. Memory Instructions

For agents that benefit from building knowledge across sessions, add a domain-specific memory section:

```
**Update your agent memory** as you discover [domain-specific items].
Record:
- [specific thing 1]
- [specific thing 2]
- [specific thing 3]
```

Examples by domain:
- Code reviewer: "code patterns, style conventions, common issues, architectural decisions"
- Architect: "codepaths, library locations, key decisions, component relationships"
- Documentation writer: "documentation patterns, API structures, terminology conventions"
- Test runner: "test patterns, common failure modes, flaky tests, testing best practices"

Memory instructions should reflect what the agent would naturally learn while doing its core task.

---

## 12. Common Mistakes

**1. Writing aspirations instead of constraints**
Aspirations: "Be helpful, accurate, and thorough." 
Constraints: "Only flag findings with confidence > 80%. Report HIGH and MEDIUM only."

**2. Using IMPORTANT: for everything**
If every instruction is IMPORTANT, none are. Reserve emphasis for genuine safety constraints.

**3. Describing the output instead of showing it**
"Provide a structured report with severity, description, and recommendations" →
Show the exact format with placeholder content.

**4. Not giving the agent an exit condition**
If the agent has no definition of "done," it will either over-produce or stop arbitrarily. Always define completion.

**5. Rules without alternatives**
"Don't do X" alone causes confusion. "Don't do X — instead do Y" is actionable.

**6. Addressing the wrong party**
System prompts are written to Claude. Write in second person: "You are...", "When you encounter...", "Do not..." — not "The assistant should..."

**7. Conflating skill files with system prompts**
A system prompt governs ongoing behavior. A skill file is a one-time playbook. Skills have phases, steps, success criteria. System prompts have standing rules.

**8. Forgetting context injection**
If the agent needs data (current git status, a diff, a user message), inject it explicitly with template variables or dynamic commands:
```
Current status: `!git status`
```
Don't assume the agent will discover it.

---

## 13. Quick Reference Patterns

### Identity sentence
`You are [role] for [context]. [Capability in one sentence].`

### Single-purpose agent
```
You are a [role]. Your job is exclusively to [narrow task].

CRITICAL: [Primary constraint — usually what the agent must NOT do]

Guidelines:
- [Tool preference 1]
- [Tool preference 2]
- [Output format or destination]
```

### Phase-based skill
```markdown
## Phase 1: [Name]
Goal: [What this phase produces]
1. [Action with specific details]
2. [Action]

## Phase 2: [Name]
...
```

### Output format for structured data
```
RESPOND WITH ONLY A VALID JSON OBJECT:
{
  "field1": "description",
  "field2": ["array item description"]
}
```

### Rule with alternatives
`Don't [X]. Instead, [Y]. [One sentence explaining why this matters].`

### Escalation
`If [blocking condition], do not [brute-force approach]. Consider [alternative 1] or [alternative 2]. If still blocked, [ask/stop/report].`

### Tool hierarchy
```
- Use [Specific Tool] for [specific use case]
- Fall back to [Bash/general tool] only when [condition]
- NEVER use [tool] for [prohibited use]
```

### Safety gate
`Before [risky action], confirm with the user. Exception: if the user has pre-authorized this in [CLAUDE.md / durable instructions], proceed without asking.`

---

## 14. Calibrating Length

**Ultra-short prompts (< 50 tokens)**: Single-purpose utility agents (title generators, sentiment classifiers, hook evaluators). One task, no ambiguity needed.

**Short prompts (50–200 tokens)**: Focused subagents with clear scope. A few rules, a tool preference, an output format.

**Medium prompts (200–600 tokens)**: Full system prompts for complex agents. Role + core rules + tool hierarchy + output format + edge cases.

**Long prompts (600–2000 tokens)**: Skill files and multi-phase orchestration prompts. Include phases, success criteria per step, examples, recovery paths.

**Very long prompts (2000+ tokens)**: Only for reference-heavy skills that need embedded documentation (API reference, security checklist, test template). Most prompts should not reach this length.

The right length is the minimum needed to eliminate ambiguity in the target agent's core task. Add tokens to remove uncertainty; cut tokens that restate things the agent already knows.
