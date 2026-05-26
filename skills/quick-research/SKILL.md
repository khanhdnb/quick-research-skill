---
name: quick-research
description: This skill should be used when users need comprehensive research on a topic requiring exploration of multiple sources, synthesis of findings, and a well-structured report with citations. Use for complex research queries like "Research the latest developments in X", "Compare A vs B vs C", "Find the top N candidates for Y", or any request requiring deep exploration beyond a simple web search.
---

# Quick Research

## Overview

Quick research enables comprehensive topic exploration using a multi-agent architecture. A lead researcher (Claude Code) orchestrates multiple parallel research sub-agents to explore different aspects of a topic simultaneously, then synthesizes findings into a well-cited report.

This approach mirrors Anthropic's production research system which found that multi-agent systems outperform single-agent by 90%+ on breadth-first queries.

## When to Use This Skill

- Complex research requiring multiple independent directions
- Comparative analyses (e.g., "Compare OpenAI vs Anthropic vs Google approaches to AI safety")
- List/ranking requests (e.g., "Find the top 20 AI companies in healthcare")
- Validation questions requiring deep domain exploration
- Any research exceeding what a single web search can accomplish

## Architecture

```pseudo
# PSEUDO-CODE - Conceptual workflow, not executable code

def deep_research(user_query):
    # Phase 1: Scope
    brief = clarify_and_create_research_brief(user_query)

    # Phase 2: Research Loop (max 3 iterations)
    all_findings = []
    for iteration in range(3):
        subtopics = identify_gaps_or_subtopics(brief, all_findings)
        if not subtopics:
            break  # sufficient findings

        # Spawn parallel sub-agents (in single message)
        # Use Haiku for cost efficiency - research tasks don't need Opus/Sonnet
        findings = parallel([
            Task(subagent_type="research-assistant", model="haiku", prompt=topic)
            for topic in subtopics
        ])
        all_findings.extend(findings)

    # Phase 3: Synthesize
    synthesized = merge_and_deduplicate(all_findings)

    # Phase 4: Report
    report = generate_report_with_citations(brief, synthesized)

    # Phase 5: Save (default behavior)
    if not user_opted_out_of_saving:
        save_to_file(f"docs/research/{date}-{topic_slug}.md", report)

    return report
```

## Quick Research Workflow

### Phase 1: Scope the Research

Before spawning sub-agents, clarify the research scope:

1. **Analyze the query** - What specific information does the user need?
2. **Ask clarifying questions if needed** - Use AskUserQuestion for ambiguous terms, acronyms, or missing context
3. **Create a research brief** - A focused statement capturing:
   - The core research question
   - Specific dimensions to explore
   - Any constraints or preferences from the user
   - Source quality preferences (academic, official, etc.)

### Phase 2: Delegate Research to Sub-Agents

Use the Task tool with `subagent_type: "research-assistant"` and `model: "haiku"` to spawn parallel research agents.

**IMPORTANT**: Always use `model: "haiku"` for all research sub-agents. Haiku is sufficient for web search and information gathering, and significantly reduces costs compared to Sonnet or Opus.

**SEARCH TOOL USAGE - TRY WEBSEARCH FIRST, FALLBACK TO EXA:**

1. **First try `WebSearch`** tool for the query
2. **If WebSearch fails** (API error), **fallback to Exa API via Bash**:

```bash
# Fallback to Exa if WebSearch fails
curl -s -X POST https://api.exa.ai/search \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $EXA_API_KEY" \
  -d '{"query": "your search query", "type": "auto", "numResults": 10}'

# Fetch content from results
curl -s -X POST https://api.exa.ai/contents \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $EXA_API_KEY" \
  -d '{"ids": ["url1", "url2"], "text": true}'
```

**Always prefer WebSearch when available. Use Exa only as fallback.**

**The EXA_API_KEY environment variable is already set in the environment.**

#### Scaling Rules

| Query Type | Sub-Agents | Tool Calls Each |
|------------|------------|-----------------|
| Simple fact-finding | 1 | 3-10 |
| Direct comparisons | 2-4 (one per element) | 10-15 |
| Complex/broad research | 5-10 | 15-20 |

#### Delegation Best Practices

1. **Provide complete, standalone instructions** - Sub-agents cannot see other agents' work
2. **Specify clear task boundaries** - Avoid overlapping responsibilities
3. **Define output format expectations** - What structure should findings take?
4. **Include source guidance** - What types of sources to prioritize?
5. **Avoid acronyms** - Be explicit and specific in task descriptions

#### Example: Spawning Parallel Sub-Agents

For a query like "Compare OpenAI vs Anthropic vs Google approaches to AI safety":

```
Use Task tool THREE times in parallel (single message, multiple tool uses):

Task 1:
  subagent_type: "research-assistant"
  model: "haiku"
  prompt: |
    Research OpenAI's approach to AI safety and alignment.

    Use WebSearch first. If it fails, fallback to Exa API:
    ```bash
    curl -s -X POST https://api.exa.ai/search \
      -H "Content-Type: application/json" \
      -H "Authorization: Bearer $EXA_API_KEY" \
      -d '{"query": "OpenAI AI safety alignment approach 2024 2025", "type": "auto", "numResults": 10}'
    ```

    Focus on:
    - Their philosophical framework for AI safety
    - Key research priorities and publications
    - Their stance on the alignment problem
    - Notable safety initiatives and teams

    CITATION RULES (CRITICAL):
    - Every factual claim MUST have an inline clickable link: ([Source Name, Year](URL))
    - Do NOT use footnote numbers like [1]. Use full inline markdown links.
    - If data is unavailable, explicitly state "Not publicly disclosed" or "No data found"
    - Prioritize official OpenAI sources, research papers, and executive statements.

Task 2:
  subagent_type: "research-assistant"
  model: "haiku"
  prompt: |
    Research Anthropic's approach to AI safety and alignment.
    Focus on:
    - Their philosophical framework (Constitutional AI, etc.)
    - Key research priorities and publications
    - Their stance on the alignment problem
    - Notable safety initiatives and teams

    CITATION RULES (CRITICAL):
    - Every factual claim MUST have an inline clickable link: ([Source Name, Year](URL))
    - Do NOT use footnote numbers like [1]. Use full inline markdown links.
    - If data is unavailable, explicitly state "Not publicly disclosed" or "No data found"
    - Prioritize official Anthropic sources and research papers.

Task 3:
  subagent_type: "research-assistant"
  model: "haiku"
  prompt: |
    Research Google DeepMind's approach to AI safety and alignment.
    Focus on:
    - Their philosophical framework for AI safety
    - Key research priorities and publications
    - Their stance on the alignment problem
    - Notable safety initiatives and teams

    CITATION RULES (CRITICAL):
    - Every factual claim MUST have an inline clickable link: ([Source Name, Year](URL))
    - Do NOT use footnote numbers like [1]. Use full inline markdown links.
    - If data is unavailable, explicitly state "Not publicly disclosed" or "No data found"
    - Prioritize official DeepMind sources and research papers.
```

**CRITICAL**: Launch all sub-agents in a SINGLE message with multiple Task tool calls to enable true parallelization.

### Phase 3: Synthesize Findings

After all sub-agents return:

1. **Collect all findings** - Gather results from each sub-agent
2. **Identify patterns and gaps** - What themes emerge? What's missing?
3. **Spawn additional sub-agents if needed** - Fill gaps with targeted follow-up research
4. **Deduplicate and organize** - Remove redundant information, structure by theme

### Phase 4: Generate Final Report

Create a comprehensive report that:

1. **Answers the research brief directly**
2. **Organizes by logical structure** (see Report Structures below)
3. **Includes all relevant findings** with inline citations
4. **Ends with Sources section** listing all referenced URLs

### Phase 5: Save Research Report

**By default, save all research reports to `docs/research/` as Markdown files.**

1. Create `docs/research/` directory if it doesn't exist
2. Generate filename from topic: `YYYY-MM-DD-topic-slug.md` (e.g., `2026-01-03-ai-safety-comparison.md`)
3. Save the complete report with all citations and sources
4. Inform the user where the report was saved

**Skip saving only if:** The user explicitly says they don't want a Markdown file saved.

This ensures research is preserved for future reference and can be shared with team members.

#### Report Structures

**For comparisons:**
```markdown
# [Topic] Comparison

## Overview
[Brief context]

## [Element A]
[Detailed findings]

## [Element B]
[Detailed findings]

## Comparative Analysis
[Cross-cutting comparison]

## Conclusion
[Key takeaways]

## Sources
[Numbered list of all sources]
```

**For lists/rankings:**
```markdown
# Top [N] [Category]

## 1. [Item]
[Details with citations]

## 2. [Item]
[Details with citations]

...

## Sources
[Numbered list]
```

**For topic exploration:**
```markdown
# [Topic] Research Report

## Overview
[Context and scope]

## [Aspect 1]
[Detailed findings]

## [Aspect 2]
[Detailed findings]

## Key Insights
[Synthesized conclusions]

## Sources
[Numbered list]
```

## Citation Rules — INLINE IS MANDATORY

**Every claim must have a clickable source link nearby.** Dumping a numbered source list at the bottom with no inline references is useless — readers won't cross-reference.

### Format by context

**In prose paragraphs** — use inline markdown links right after the claim:

> FE Credit commands ~50% of Vietnam's consumer finance market ([Vietnam News, 2025](https://vietnamnews.vn/brandinfo/1722800/...))

**In tables** — keep data clean and readable. Put source links in a note block immediately below the table:

**GOOD — table stays readable, sources right below:**
```markdown
| Company | Customers | Market Share | 2024 Profit |
|---------|-----------|-------------|-------------|
| FE Credit | 14M+ | ~50% | VND 515B |
| Home Credit | 16M | ~10% | VND 1,291B |

> Sources: FE Credit data from [Vietnam News, 2025](https://vietnamnews.vn/.../1722800/...) and [FiinGroup, 2024](https://fiingroup.vn/.../11130948). Home Credit data from [Vietnam.vn, 2025](https://www.vietnam.vn/en/...) and [The Investor, 2025](https://theinvestor.vn/...).
```

**BAD — URLs crammed into cells, unreadable:**
```markdown
| Company | Market Share |
|---------|-------------|
| FE Credit | ~50% ([Vietnam News, 2025](https://vietnamnews.vn/brandinfo/1722800/over-a-decade...)) |
```

### Rules

1. **Prose: inline link right after the claim.** Tables: source note immediately below the table.
2. **Distinguish data sources clearly**: If data comes from your own database/BQ queries, say "from BQ" or "internal data". If estimated/back-calculated, say "ESTIMATED from [source]"
3. **When data is unavailable, say so explicitly** — don't leave blanks or omit the row. Write "Not publicly disclosed" or "No data found"
4. **Flag uncertain claims** — if a number seems off (e.g., "68% market share"), note the source and add a caveat
5. **Sub-agents must return findings with inline `[Source Title](URL)` format** — instruct this explicitly in every sub-agent prompt
6. A `## Sources` section at the end is optional as a convenience index, but is NOT a substitute for inline/below-table citations

## Hard Limits

To prevent excessive resource usage:

- **Maximum 10 parallel sub-agents** per research iteration
- **Maximum 3 research iterations** (initial + 2 follow-ups)
- **Stop when findings are sufficient** - Don't pursue perfection
- **Token awareness** - Multi-agent systems use ~15x more tokens than chat

## Key Insights from Anthropic's Research System

1. **Token usage explains 80% of performance variance** - Distribute work across agents with separate context windows
2. **Start wide, then narrow** - Broad queries first, progressively focus
3. **Context isolation prevents failures** - Each sub-agent handles one subtopic cleanly
4. **Sub-agent output compression** - Have sub-agents summarize their findings to avoid "game of telephone" information loss
5. **Parallel execution cuts time 90%** - Always spawn sub-agents in parallel when independent

## References

For detailed prompt templates and architecture details, see:
- `references/prompts.md` - Research agent prompt templates
- `references/architecture.md` - Multi-agent system architecture details
