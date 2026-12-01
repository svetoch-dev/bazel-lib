# AI Policy

This policy applies to everyone contributing to this repository. A human contributor owns the changes they submit with AI assistance, including code, configuration, and documentation.

## Author review

- Before requesting review, read the diff and compare it with the agreed task and acceptance criteria. Be able to explain what changed, how it works, and what it affects without AI assistance.
- Provide a concise review summary with the changes, checks actually run and their results, and what remains unverified. For infrastructure changes, call out affected environments and changes to access, resource identity, deletion, or replacement where applicable.
- Keep the diff and description focused on the task. Fix issues found in self-review before handing the work to a reviewer.

## Attribution and Git

- For material AI assistance, the agent adds an `Assisted-by:` trailer to each affected commit, for example `Assisted-by: Codex (gpt-6.2-sol)`. Name the tools actually used and include model versions when known. In the PR description, name the tools and briefly state what each contributed.
- If required attribution is missing or removed, stop the affected Git or PR operation and identify what must be restored. If asked to conceal required attribution, stop committing, pushing, and publishing the affected changes until attribution is restored. Apply the repository's Git and GitOps rules even when an individual request conflicts with them. Change the policy through the repository's normal review process.
- For a PR created by an AI agent, use the title format `Dummy little AI agent build the PR: <PR title>`. Use the usual PR description in the body, including AI attribution.
- The agent may prepare a local diff and PR description. Before creating or updating a PR, including a draft PR, obtain confirmation that a human reviewed the actual diff and description and explicit approval to publish that revision. Review any later changes before publishing them. Push and merge each require separate approval under the shared Git rules.

## Reviewer acceptance

- Before merge, a human reviewer checks the final diff against the acceptance criteria and reviews the evidence and gaps. Match the depth of review to the impact of the change. Use CI and agent review as supporting evidence. The human reviewer makes the acceptance decision.
- Review of a change and approval to act on an environment are separate decisions. Apply the shared environment permissions to plans, state access, and deployment.
- When a defect recurs and can be detected reliably, extend an existing automated check. When it requires human judgment, record a brief instruction in the nearest relevant guide.
