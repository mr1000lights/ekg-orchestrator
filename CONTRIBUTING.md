# Contributing

## Ground rules

1. **Append, don't rewrite.** New capabilities become a new numbered phase (Phase 5, 6, ...) and
   a new row in the Agent Roster table in `master_prompt_v1.md`, with a line in the Extension
   Log. Don't edit Phases 1-4 to bolt on unrelated behavior — that's how prompts rot.
2. **The Phase 3 gate is load-bearing — protect it.** Any change to the durability rubric or the
   HLD-trigger threshold needs a worked example showing the gate still holds (i.e., it still
   says "no overhaul required" for a merely-debt-ridden system, and still triggers for a
   genuinely fatal one). Use the fixtures in `enterprise-pipeline-fixtures` to check this.
3. **Show your reasoning, not just your score.** Any scoring or assessment output should stay
   audit-able — evidence from the actual files, not generic praise or generic alarm.

## What's useful to contribute

- New phases (e.g., a cost-estimation agent, a compliance-mapping agent).
- Refinements to the Durability Assessor rubric based on real-world false positives/negatives.
- Additional validated runs against new fixture repos (pair with a PR to
  `enterprise-pipeline-fixtures` if you're adding a new fixture).
- Documentation improvements — this project lives or dies by how clearly the prompt itself is
  written, since that's the whole "codebase."

## Submitting

Open a PR describing what phase/capability you're adding or changing, and include a sample run
(input + output) demonstrating it works as intended.
