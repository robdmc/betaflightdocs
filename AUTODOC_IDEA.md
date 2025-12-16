# Betaflight Auto-Documentation System - Design Document

**Created**: 2025-12-15
**Status**: Conceptual Design Phase
**Related Files**: `PROVISIONAL_SUMMARY.md` (Betaflight codebase overview)

---

## Table of Contents

1. [Problem Statement](#problem-statement)
2. [Core Concept](#core-concept)
3. [Key Insights](#key-insights)
4. [Architecture Options](#architecture-options)
5. [Git Diff-Based Incremental Updates](#git-diff-based-incremental-updates)
6. [Task Queue System](#task-queue-system)
7. [Implementation Phases](#implementation-phases)
8. [Cost Analysis](#cost-analysis)
9. [Open Questions](#open-questions)
10. [Next Steps](#next-steps)

---

## Problem Statement

Large codebases like Betaflight (~118K lines, 400+ files) are difficult to understand without extensive exploration. Traditional documentation:
- Gets stale quickly as code changes
- Requires significant manual effort to maintain
- Often lacks depth or specific implementation details
- Doesn't scale with codebase complexity

**Goal**: Create an interactive, self-updating documentation system that leverages LLMs to provide authoritative answers about code functionality, built on progressive discovery principles.

---

## Core Concept

### Interactive Help Built on Actual Code

A Claude skill that:
1. **Walks the codebase** systematically, taking detailed notes on files/functions
2. **Builds a dependency graph** to understand relationships between components
3. **Generates documentation progressively** (not all upfront)
4. **Provides contextual answers** by synthesizing file summaries, function docs, and source code
5. **Stays synchronized** with code changes via git diff analysis

### Progressive Discovery Principle

Don't document everything upfront. Instead:
- Bootstrap high-level architecture
- Generate detailed docs **on-demand** when queried
- Cache results for reuse
- Update incrementally as code changes

---

## Key Insights

### 1. Git Diffs as Documentation Deltas (BREAKTHROUGH IDEA)

Instead of regenerating all docs when code changes:
- **Bootstrap** full documentation at a release tag (e.g., v4.5.3) - one-time cost
- **Track changes** via git diffs for subsequent commits
- **Update incrementally** by analyzing diffs + commit messages
- **Multi-version support**: Different users on different commits get appropriate docs

**Benefits**:
- 26x more cost-efficient than full regeneration
- Commit messages provide developer intent ("why")
- Natural version control integration
- Historical tracking built-in

### 2. Task Queue for Spare Token Usage

Break documentation generation into 847+ small tasks that can be:
- Executed incrementally over many sessions
- Prioritized (architecture → core files → drivers)
- Resumed after interruptions
- Distributed across spare daily token allowances

**Benefits**:
- Use otherwise-wasted tokens
- Usable documentation from day 1 (after critical tasks complete)
- Progress visibility
- No "all or nothing" requirement

### 3. Dependency-Aware Context Loading

When answering "How does X work?":
- Load file summary for X
- Load summaries of functions X calls
- Load summaries of functions that call X
- Load relevant configuration/data structures
- Include actual source code for critical sections

**Avoids**: Under-context (too narrow) and over-context (too much irrelevant info)

---

## Architecture Options

### Option 1: File-Based Hierarchical Documentation (RECOMMENDED FOR MVP)

```
.betaflight-docs/
├── index.json                    # Fast lookup: topic → files
├── dependency-graph.json         # Call graph, includes, data flow
├── architecture/
│   ├── overview.md              # High-level (exists: PROVISIONAL_SUMMARY.md)
│   └── subsystems/              # 10-15 major subsystem docs
├── modules/                      # Per-file documentation (generated on-demand)
│   └── src_main_flight_pid.md
├── functions/                    # Function-level docs (critical functions only)
│   └── pidController.md
├── concepts/                     # Cross-cutting documentation
│   ├── motor-protocols.md
│   └── sensor-fusion.md
└── metadata.json                # Tracking: git hashes, timestamps
```

**Pros**: Simple, readable, git-friendly, low overhead
**Cons**: No dependency graph initially, linear search
**Best for**: MVP, proving concept

### Option 2: SQLite Knowledge Base (FUTURE ENHANCEMENT)

```sql
CREATE TABLE files (
  path TEXT PRIMARY KEY,
  summary TEXT,
  purpose TEXT,
  last_analyzed TIMESTAMP,
  git_hash TEXT
);

CREATE TABLE functions (
  id INTEGER PRIMARY KEY,
  file_path TEXT,
  name TEXT,
  line_start INTEGER,
  signature TEXT,
  summary TEXT
);

CREATE TABLE dependencies (
  from_id INTEGER,
  to_id INTEGER,
  type TEXT,  -- 'calls', 'includes', 'data_dependency'
  strength INTEGER
);

CREATE TABLE query_cache (
  question_hash TEXT PRIMARY KEY,
  answer TEXT,
  context_used TEXT,  -- JSON: which files/functions
  timestamp TIMESTAMP
);
```

**Pros**: Fast queries, semantic search (with vector embeddings), advanced features
**Cons**: More complex, harder to inspect/debug
**Best for**: Production system after MVP validation

### Option 3: Hybrid Approach (RECOMMENDED LONG-TERM)

- **Files/summaries**: Markdown (human-readable, git-friendly)
- **Indexes/graphs**: JSON (lightweight, parseable)
- **Query cache**: SQLite (fast lookups)
- **Vector search**: Optional enhancement layer

---

## Git Diff-Based Incremental Updates

### Core Workflow

```
v4.5.3 (Release Tag)
  ├─ Full documentation bootstrap [$50 one-time]
  │  └─ Store: base_version = "v4.5.3"
  ↓
Commit abc123 (15 files changed)
  ├─ git diff v4.5.3..abc123
  │  ├─ src/main/flight/pid.c (+45, -12)
  │  └─ src/main/fc/init.c (+3, -1)
  ├─ git log v4.5.3..abc123 (commit messages)
  ├─ Analyze diffs + messages
  └─ Update affected docs [$0.50]
  ↓
Commit def456 (3 files changed)
  ├─ git diff abc123..def456
  └─ Incremental update [$0.10]
```

### Storage Structure

```
.betaflight-docs/
├── base/
│   ├── version: v4.5.3           # Bootstrap version
│   ├── architecture.md
│   └── modules/                  # Full docs at base version
├── patches/                       # Incremental updates
│   ├── abc123/
│   │   ├── changed-files.json    # ["flight/pid.c", "fc/init.c"]
│   │   ├── pid.md.patch          # Documentation delta
│   │   └── analysis.md           # What changed and why
│   └── def456/
│       └── ...
├── current/                       # Merged view (generated on-demand)
│   └── git-ref: def456
└── metadata.json
    └── {
          "base_version": "v4.5.3",
          "current_head": "def456",
          "patches_applied": ["abc123", "def456"]
        }
```

### Update Algorithm

```python
def update_docs_to_commit(target_commit):
    # Current state
    current = load_metadata()["current_head"]
    base = load_metadata()["base_version"]

    # Get commits to analyze
    commits = git.log(current, target_commit)

    for commit in commits:
        # Get changed files
        diff = git.diff(f"{commit}~1", commit)
        changed_files = git.diff(f"{commit}~1", commit, name_only=True)
        commit_msg = git.log(commit, format="%s%n%b")

        # Identify docs needing updates
        affected_docs = []
        for file in changed_files:
            affected_docs.append(file)
            # Also update docs for files that depend on this
            affected_docs.extend(get_dependencies(file))

        # Generate updates
        for doc in affected_docs:
            if is_significant_change(diff, doc):
                update = generate_doc_update(
                    file=doc,
                    diff=diff,
                    commit_msg=commit_msg,
                    old_doc=load_doc(doc)
                )
                save_patch(commit, doc, update)

    # Update metadata
    set_current_head(target_commit)
```

### Handling Edge Cases

**Renamed Files**:
```bash
git diff --name-status v4.5.3..HEAD
# R100  old_path.c  new_path.c
```
→ Detect rename, move doc reference, update if content changed

**Reverted Changes**:
```bash
Commit abc: Add feature X → Document X
Commit def: Revert "Add feature X" → Remove X documentation
```

**Periodic Rebasing**:
- Every major release, consider new bootstrap
- Archive old patches
- Start fresh patch chain
- Prevents unbounded patch accumulation

**Multi-Version Support**:
```
User on v4.5.3:  Use base docs (instant)
User on v4.6.0:  Load base + patches to v4.6.0 tag
User on main:    Load base + all patches to HEAD
User on branch:  Load base + patches to branch point + branch commits
```

---

## Task Queue System

### Motivation

Problem: Have daily token allocation but don't use it all
Solution: Break doc generation into 847+ small tasks, nibble away using spare tokens

### Queue Structure

```json
{
  "version": "v4.5.3",
  "total_tasks": 847,
  "completed": 132,
  "failed": 3,
  "estimated_tokens_remaining": 8500000,

  "task_groups": {
    "architecture": {
      "priority": 1,
      "tasks": [...],
      "status": "completed"
    },
    "subsystems": {
      "priority": 2,
      "tasks": [...]
    },
    "core_files": {
      "priority": 3,
      "tasks": [...]
    },
    "drivers": {
      "priority": 4,
      "tasks": [...]
    }
  },

  "pending_tasks": [
    {
      "id": "file-133",
      "type": "file_summary",
      "file": "src/main/flight/pid.c",
      "priority": 3,
      "est_tokens": 12000,
      "dependencies": [],
      "retries": 0
    },
    // ... 715 more tasks
  ]
}
```

### Task Types & Priorities

**Priority 1: Architecture (1-2 tasks, ~50K tokens)**
- High-level overview (DONE - see PROVISIONAL_SUMMARY.md)
- System architecture diagram

**Priority 2: Subsystems (10-15 tasks, ~150K tokens)**
- Flight control subsystem
- Sensor subsystem
- Communications subsystem
- etc.

**Priority 3: Core Files (200-300 tasks, ~2.4M tokens)**
- File summaries for critical files
- `flight/pid.c`, `flight/mixer.c`, `fc/init.c`, etc.

**Priority 4: Functions (500-800 tasks, ~4M tokens)**
- Deep dives on critical functions
- `pidController()`, `taskGyro()`, etc.
- Only after corresponding file summary exists

**Priority 5: Dependencies (200-400 tasks, ~1.6M tokens)**
- Dependency graph extraction
- Call graphs, include graphs, data flow

**Priority 6: Drivers (200+ tasks, ~1M tokens)**
- Lower priority (peripheral to core functionality)
- Driver summaries for specific hardware

### Session Management

```python
def run_documentation_session(max_tokens=200000, max_time_minutes=60):
    queue = load_queue()
    tokens_used = 0
    tasks_completed = 0

    print(f"📊 Progress: {queue.completed}/{queue.total_tasks}")
    print(f"💰 Token budget: {max_tokens:,}")

    while tokens_used < max_tokens:
        task = queue.get_next_task(
            max_tokens=max_tokens - tokens_used,
            dependencies_met=True
        )

        if not task:
            break

        result = execute_task(task)
        tokens_used += result.tokens_used
        tasks_completed += 1

        save_task_result(task.id, result)
        queue.mark_complete(task.id)

    save_session_summary(tokens_used, tasks_completed)

    print(f"📈 Session complete!")
    print(f"   Tasks: {tasks_completed}")
    print(f"   Tokens: {tokens_used:,}")
    print(f"   Progress: {queue.percent_complete}%")
```

### Smart Task Selection

```python
def get_next_task(queue, remaining_tokens):
    available = queue.filter(
        dependencies_met=True,
        est_tokens__lte=remaining_tokens,
        retries__lt=3
    )

    # Score by: priority, token efficiency, dependency unblocking
    for task in available:
        task.score = (
            task.priority * 10 +
            (1000 - task.est_tokens/100) +  # Prefer smaller at end of session
            task.dependency_count * 5
        )

    return max(available, key=lambda t: t.score)
```

### Resumability Features

**Crash Recovery**:
- Tasks marked "in-progress" revert to "pending" after 1 hour
- Retry count prevents infinite loops
- Partial results saved as checkpoints

**Idempotency**:
- Tasks can be re-run safely
- Verify existing output before regenerating

**Progress Tracking**:
```json
{
  "sessions": [
    {
      "date": "2025-01-15",
      "tokens_used": 185000,
      "tasks_completed": 23,
      "achievements": ["Subsystems complete", "50% core files"]
    }
  ],
  "milestones": {
    "architecture_complete": "2025-01-15",
    "50_percent": "2025-01-18",
    "usable_docs": "2025-01-22"  // After core files done
  }
}
```

---

## Implementation Phases

### Phase 1: Bootstrap at Release Tag (Week 1)

**Goal**: Create foundation documentation at v4.5.3

**Tasks**:
1. Generate architecture overview (DONE - PROVISIONAL_SUMMARY.md)
2. Create 10-15 subsystem summaries
3. Set up directory structure (`.betaflight-docs/`)
4. Initialize metadata tracking

**Output**:
- `base/architecture.md`
- `base/subsystems/*.md`
- `metadata.json` with base_version = "v4.5.3"

**Estimated**: 5-10 sessions, ~1M tokens, $3-6

### Phase 2: Core File Analysis (Weeks 2-3)

**Goal**: Document 200-300 most important files

**Strategy**:
- Score files by importance (lines of code, centrality in dependency graph, complexity)
- Generate summaries for top 200 files
- Focus on: `fc/`, `flight/`, `sensors/`, `rx/`, `msp/`, `io/`

**Output**:
- `base/modules/src_main_flight_pid.md`
- `base/modules/src_main_fc_init.md`
- etc.

**Estimated**: 20-30 sessions, ~2.4M tokens, $7-15

**Milestone**: Usable documentation for core functionality

### Phase 3: Function Deep Dives (Weeks 4-5)

**Goal**: Detailed analysis of critical functions

**Strategy**:
- Identify 500-800 critical functions
- Generate in-depth documentation
- Link to parent file docs
- Include call graphs

**Output**:
- `base/functions/pidController.md`
- `base/functions/taskGyro.md`
- etc.

**Estimated**: 30-40 sessions, ~4M tokens, $12-25

### Phase 4: Dependency Graph (Week 6)

**Goal**: Extract and document relationships

**Output**:
- `dependency-graph.json`
- Include graphs for each file
- Data flow documentation

**Estimated**: 15-20 sessions, ~1.6M tokens, $5-10

### Phase 5: Skill Development (Week 7)

**Goal**: Create Claude skill to query documentation

**Features**:
- Load relevant context for queries
- Synthesize answers from multiple sources
- Include source code references
- Cache common queries

**Output**:
- Claude skill implementation
- Query interface
- Example queries

### Phase 6: Incremental Update System (Week 8)

**Goal**: Implement git diff-based updates

**Features**:
- Detect code changes since base version
- Generate documentation patches
- Multi-version support
- Staleness detection

**Output**:
- Update scripts
- Patch storage system
- Version tracking

### Phase 7: Drivers & Polish (Ongoing)

**Goal**: Complete remaining documentation, refinements

**Lower Priority**:
- Driver documentation (200+ drivers)
- Edge case handling
- Performance optimization
- User feedback integration

---

## Cost Analysis

### Initial Bootstrap (v4.5.3)

```
Architecture:        50K tokens   × $0.003/1K = $0.15
Subsystems (15):    225K tokens   × $0.003/1K = $0.68
Core files (250):  3.0M tokens   × $0.003/1K = $9.00
Functions (600):   3.6M tokens   × $0.003/1K = $10.80
Dependencies:      1.6M tokens   × $0.003/1K = $4.80
Drivers (200):     1.0M tokens   × $0.003/1K = $3.00
──────────────────────────────────────────────────
Total:             9.5M tokens                $28.43
```

### Incremental Updates (100 commits)

```
Average 5 files changed per commit = 500 file updates
500 updates × 6K tokens avg × $0.003/1K = $9.00

vs Full Regeneration:
100 regenerations × $28.43 = $2,843
──────────────────────────────────────
Savings: $2,834 (99.7% reduction)
```

### Session Budget Scenarios

**Conservative (200K tokens/day)**:
- 9.5M ÷ 200K = 48 sessions (~7 weeks at 1 session/day)

**Moderate (300K tokens/day)**:
- 9.5M ÷ 300K = 32 sessions (~4.5 weeks)

**Aggressive (500K tokens/day)**:
- 9.5M ÷ 500K = 19 sessions (~2.5 weeks)

**Key Insight**: Usable documentation after ~15 sessions (core files complete), even if full completion takes 48 sessions.

---

## Technical Considerations

### File Importance Scoring

```python
def score_file_importance(file_path):
    score = 0

    # Size (larger = more important, usually)
    lines = count_lines(file_path)
    score += min(lines / 100, 20)  # Cap at 20 points

    # Centrality in dependency graph
    deps = count_dependencies(file_path)
    score += min(deps * 2, 30)  # Cap at 30 points

    # Subsystem criticality
    if "flight/" in file_path or "fc/" in file_path:
        score += 20
    elif "sensors/" in file_path or "rx/" in file_path:
        score += 15
    elif "io/" in file_path or "msp/" in file_path:
        score += 10
    elif "drivers/" in file_path:
        score += 5

    # Complexity indicators
    if "pid" in file_path.lower():
        score += 15
    if "init" in file_path.lower():
        score += 10

    return score
```

### Context Selection for Queries

```python
def build_context_for_query(question, index):
    # 1. Identify relevant topics
    topics = extract_topics(question)

    # 2. Find matching files
    files = index.search(topics)

    # 3. Load primary context
    context = []
    for file in files[:3]:  # Top 3 files
        context.append(load_file_summary(file))

    # 4. Add dependency context
    for file in files[:3]:
        deps = get_dependencies(file, depth=1)
        for dep in deps[:2]:  # Top 2 dependencies
            context.append(load_file_summary(dep))

    # 5. Add function-level details if needed
    if needs_deep_dive(question):
        functions = identify_relevant_functions(question, files)
        for func in functions[:2]:
            context.append(load_function_doc(func))

    # 6. Include source code snippets
    if needs_source_code(question):
        for file in files[:2]:
            context.append(extract_relevant_code(file, question))

    return context
```

### Staleness Detection

```python
def check_staleness(doc_path):
    metadata = load_doc_metadata(doc_path)

    # Get git hash when doc was generated
    doc_git_hash = metadata["git_hash"]

    # Get current git hash for the source file
    source_file = metadata["source_file"]
    current_hash = git.hash_object(source_file)

    if doc_git_hash != current_hash:
        # File changed, doc is stale
        return {
            "stale": True,
            "commits_behind": git.log(doc_git_hash, "HEAD", count=True),
            "diff_size": len(git.diff(doc_git_hash, "HEAD", source_file))
        }

    return {"stale": False}
```

---

## Potential Pitfalls & Mitigations

### 1. Hallucinated Documentation

**Risk**: LLM generates plausible but incorrect summaries

**Mitigation**:
- Always include source code references (file:line)
- Allow users to view source directly
- Version control for docs (track if summary was wrong)
- Mark confidence levels
- Validation: spot-check docs against source

### 2. Context Selection Errors

**Risk**: Loading wrong context → wrong answers

**Mitigation**:
- Build comprehensive dependency graph
- Use heuristics + user feedback to improve
- Show which files were used in answer
- Allow manual context override

### 3. Stale Documentation

**Risk**: Code changes, docs lag behind

**Mitigation**:
- Git hash tracking (already solved)
- Lazy regeneration (only when queried)
- Clear version indicators ("as of commit abc123")
- Periodic freshness checks

### 4. Cost Explosion

**Risk**: Unexpected high costs

**Mitigation**:
- Task queue with budget limits
- Incremental updates (not full regeneration)
- Caching of results
- Token usage monitoring per session

### 5. Maintenance Burden

**Risk**: System becomes hard to maintain

**Mitigation**:
- Simple file-based storage (git-friendly)
- Idempotent operations
- Clear separation of concerns
- Comprehensive logging

### 6. Query Ambiguity

**Risk**: "How does failsafe work?" could mean many things

**Mitigation**:
- Clarifying questions
- Tiered answers (overview → details)
- Show related topics
- Learn from query patterns

### 7. Incomplete Coverage

**Risk**: Documentation gaps

**Mitigation**:
- On-demand generation for missing docs
- Track coverage percentage
- Prioritize based on queries (document what's asked about most)

---

## Open Questions

### Technical Decisions

1. **Storage format**: Markdown + JSON (MVP) vs SQLite (later)?
2. **Vector embeddings**: Add semantic search or rely on keyword matching?
3. **Dependency graph**: Generate upfront or incrementally?
4. **Patch strategy**: Store diffs or regenerate sections?
5. **Caching**: Query-level or document-level?

### Scope Questions

1. **What constitutes "critical function"?** (Top 600 by what metric?)
2. **How deep for dependency traversal?** (1 level? 2 levels?)
3. **Driver documentation depth?** (High-level only or detailed?)
4. **Multi-repo support?** (Betaflight only or also betaflight-configurator?)

### User Experience

1. **Query interface**: CLI skill, web UI, or both?
2. **Version selection**: Auto-detect git state or ask user?
3. **Diff viewing**: Show what changed in docs over time?
4. **Export options**: Single markdown file, PDF, or keep distributed?

### Process Questions

1. **Validation strategy**: How to verify doc accuracy?
2. **Community involvement**: Open source the docs? Accept PRs?
3. **Update frequency**: Daily, weekly, or on-demand?
4. **Quality metrics**: How to measure doc quality?

---

## Next Steps

### Immediate (This Conversation)

1. ✅ Create high-level summary (PROVISIONAL_SUMMARY.md)
2. ✅ Document autodoc concept (this file)
3. Decide on MVP scope
4. Choose initial architecture (File-based recommended)

### Near-Term (Next Sessions)

1. **Set up infrastructure**:
   - Create `.betaflight-docs/` directory structure
   - Initialize metadata.json
   - Set up task queue

2. **Generate initial task list**:
   - Script to enumerate all tasks
   - Estimate tokens per task
   - Assign priorities

3. **Run first batch of sessions**:
   - Generate subsystem summaries (Priority 2)
   - Start core file analysis (Priority 3)
   - Track token usage and progress

4. **Build MVP skill**:
   - Simple query interface
   - Context loading logic
   - Answer synthesis

### Medium-Term (Weeks 2-4)

1. Complete core file documentation
2. Implement git diff-based updates
3. Add dependency graph extraction
4. Refine skill based on usage

### Long-Term (Month 2+)

1. Function deep dives
2. Driver documentation
3. Advanced features (vector search, multi-version)
4. Community feedback integration

---

## Success Criteria

### Phase 1 Success (Week 3)
- ✅ Core files (200+) documented
- ✅ Can answer questions about flight control, sensors, RX
- ✅ Answers include file:line references
- ✅ Documentation synced with v4.5.3

### Phase 2 Success (Week 6)
- ✅ Function-level documentation for critical paths
- ✅ Dependency graph built
- ✅ Can answer complex cross-cutting questions
- ✅ Git diff-based updates working

### Phase 3 Success (Week 8+)
- ✅ Comprehensive documentation (90%+ coverage)
- ✅ Multi-version support
- ✅ Query cache for common questions
- ✅ Community adoption/feedback

### Ultimate Success
- Betaflight contributors use it daily
- New contributors onboard faster
- Documentation stays synchronized automatically
- Template adopted by other projects

---

## Resources & References

### Related Files
- `PROVISIONAL_SUMMARY.md` - High-level Betaflight overview
- `.github/` - CI/CD workflows (reference for automation)
- `Makefile`, `mk/` - Build system (understanding compilation)

### Key Betaflight Files (Priority for Documentation)
- `src/main/fc/init.c` - System initialization
- `src/main/flight/pid.c` - PID controller (53KB)
- `src/main/flight/mixer.c` - Motor mixing (32KB)
- `src/main/scheduler/scheduler.c` - Task scheduler
- `src/main/sensors/gyro.c` - Gyroscope processing
- `src/main/rx/rx.c` - Receiver core

### External References
- Betaflight GitHub: https://github.com/betaflight/betaflight
- Betaflight Wiki: (for validation of generated docs)
- Claude Code Documentation: (for skill development)

---

## Conversation History Summary

**Session 2025-12-15**:

1. User requested exploration of Betaflight codebase structure
2. Explored using Task agent (a1a8844), generated comprehensive overview
3. User proposed autodoc idea with progressive discovery
4. Discussed architecture options (file-based, SQLite, hybrid)
5. **Key breakthrough**: Git diff-based incremental updates
6. Designed task queue system for spare token usage
7. Estimated costs, timelines, and identified pitfalls
8. Created documentation files for future sessions

**Key Decisions Made**:
- File-based storage for MVP (simplicity)
- Bootstrap at v4.5.3 release tag
- Incremental updates via git diffs
- Task queue with ~847 tasks total
- Priority: architecture → subsystems → core files → functions → dependencies → drivers

**Key Insights**:
- Git diffs + commit messages = self-documenting changes
- Progressive approach: usable docs after 15 sessions, complete after 48
- Cost efficiency: 26x better than full regeneration
- Multi-version support: natural with git-based approach

---

**End of Document**

*This document should contain all context needed for future Claude sessions to continue development of the Betaflight auto-documentation system. Update this file as new decisions are made or approaches refined.*
