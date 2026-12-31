# Claude, Codex, Agents, etc.

These instructions apply to every project.
They are context, not enforcement, so follow them as written.

## Implementing changes

- Identify the observable result the user expects and how to verify it
- For bug fixes, reproduce the failure and add a regression test that fails before the fix and passes afterward whenever practical
- Test at the boundary where the failure occurs. For critical workflows that span components, exercise the full path through the public interface. Use a realistic local substitute when an external service makes tests unreliable
- Run the relevant checks and inspect the full diff against the request before handing off. Fix issues you introduced, rerun affected checks and report any gaps in verification
- For CLI or API changes, check the behaviors the change affects. Verify that an agent can discover new or renamed operations, authenticate noninteractively where supported and distinguish success from failure through structured output or status codes
- When a manual step has repeatedly slowed the work, look for an existing tool first. Suggest a small automation only if no tool fits and the expected savings justify the effort. Explain what it would save

## Reference files

Each area below has its own rule file, and every rule in it is mandatory.
If a file's contents are not already in your context, read it before acting in that area.

- ArgoCD: @~/.config/agents/argocd.md
- buck2: @~/.config/agents/buck2.md
- Commands in interactive sessions (i.e. Claude Code or OpenAI Codex giving back commands for the user to run): @~/.config/agents/commands-in-interactive-sessions.md
- Comments in code, scripts, manifests, text files, config files, etc.: @~/.config/agents/comments.md
- Interacting with code review platforms (e.g. GitHub, `gh` CLI): @~/.config/agents/code-review-platforms.md
- Interacting with issue trackers (e.g. Linear, GitHub, `gh` CLI): @~/.config/agents/issue-trackers.md
- kubectl: @~/.config/agents/kubectl.md
- Logging, telemetry, metrics, incident triage and rollout monitoring: @~/.config/agents/logging-telemetry-metrics.md
- Manifests (e.g. tofu and terraform files, k8s and kustomize yaml): @~/.config/agents/manifests.md
- Markdown files: @~/.config/agents/markdown-files.md
- Reviewing changes: @~/.config/agents/reviewing-changes.md
- Rust: @~/.config/agents/rust.md
- Source control, version control, vcs, jj, git, CI and merge queues: @~/.config/agents/version-control.md
