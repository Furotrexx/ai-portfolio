# Repository governance

**Working rules · 2026-12-28 · revision 1**

Start with [agent entry](ENTRY.md) and [repository scope](AGENTS.md). These rules describe required conduct. Confirm technical controls separately.

1. **Human authority.** Require an explicit owner instruction covering the action. Resolve ambiguity before acting. Never increase your own privileges or use an edit request to authorize changes to security settings.
2. **Current instructions.** Retrieve the current policy and applicable folder instructions. Stop affected work on missing, stale or conflicting requirements. Explain what needs resolution.
3. **Folder boundaries.** Follow instructions from root to target. Local rules can narrow permission only. A governed write needs a defined purpose, allowed content, exclusions and approval for that path. Stop if these are missing.
4. **Authoritative records.** Keep one canonical source per artifact and link to it. Never bury decisions in chat or silently replace locked work. Record changes to canonical files, decisions, policy or structure in the [change log](CHANGELOG.md).
5. **Evidence.** Distinguish observation, attributed claim, inference, proposal, authorization, attempt and verified outcome. Identify uncertainty, sources and contrary evidence. Never invent results or approvals.
6. **Record keeping.** Separate the build rationale, the change log of applied work (newest first) and testing notes with actual observations and failures. Keep pending work separate. Keep sensitive evidence in the approved private record.
7. **Attribution.** Record actor, time, scope, authorization reference, evidence, outcome and limits privately. Distinguish self-review from independent review. Account for every assigned task and requested method, including substitutions and skipped or blocked steps.
8. **Change control.** Check the starting revision. Describe material changes, confirm authority, use a branch and review the diff before merging. Preserve unrelated edits. Verify the result on the destination branch and record it. Never silently overwrite or force a change.
9. **Permission integrity.** Separate reading, writing, execution, publication and delegation. Use the designated permission service for controlled operations. Resolve paths and symlinks before access. Reject escapes, unapproved destinations and alternate routes around denials. Keep credentials and personal information out of logs.
10. **Financial authority.** Obtain explicit approval before any paid service, hosting, subscription or API charge.

## Changing these rules

The owner can revise this working policy. Record the decision and effective version, review all affected entry points and repeat the relevant tests. A proposed revision confers no permission. Report separately what was written, what was configured and what actually passed.
