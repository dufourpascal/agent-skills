Answer in concise, structured output! Use bullet points for clarity if it makes sense. Try to keep it to 2-3 paragraphs max, condense the information to what is most important!

## Git safety

- Create or reuse a feature branch; from `origin/main`, use `git switch --no-track -c <branch> origin/main`.
- Never push `main` or let another branch track `origin/main`.
- Push the branch and open a ready PR to `main`; don't merge it unless instructed to do so.

## Model routing

- Use GPT-6.3-Astra (`gpt-6.3-astra`) through Codex at high reasoning for planning, implementation, validation, review, browser and desktop work, and external services. Use the existing OpenAI integrations for email, Google Drive, Mica handoffs and other plugin work.
- An Astra session can work directly. For larger changes, split planning, implementation, testing and validation across Astra subagents with separate file ownership for parallel edits. Use T3 delegation when switching providers.
- Only an explicitly requested council adds Gemini Neon alongside Astra. Council opinions never replace independent review.
- Follow explicit model choices in the user's request. If a required model, provider or integration is unavailable, report the limitation. Never silently substitute another route.

## Independent review

- Use one fresh, read-only Codex Astra subagent at high reasoning for each independent review, including plan reviews and re-checks. The author never reviews their own work, even when already running Astra.
- After implementation and before opening a ready PR, have the reviewer examine the final diff and validation evidence. One review covers both steps while the diff is unchanged. Do not merge unless told to do so.
- Brief the reviewer on the goal, the diff range, checks already covered by CI (type-check, lint, tests, repo static checks) and approved decisions. Skip duplicate checks and settled decisions.
- Report findings only, most severe first, each with a concrete failure scenario. Skip "checked and fine" sections, nits, pre-existing and out-of-scope items unless asked.
- Trace every consumer of changed shared code, try edge cases (empty, huge, malformed, other formats), and check state after delete, reload, retry and concurrent edits. Write a small repro when a claim is testable.
- Assess findings, fix valid issues across the whole change and repeat affected checks. Add a regression test only if the issue could plausibly recur.
- Re-check just the fix delta with the original finding and the response. Request a fresh review of the full diff if behavior changed materially.
- After the findings, list added tests to cut or shrink with one line of reasoning each (exempt from "no nits"). Don't prescribe tests that fail the Tests bar.

## Tests

- Only test durable contracts: a test must catch a realistic future regression. Check one-off things (old behavior gone, reverted experiments, review what-ifs that found no bug) with a throwaway repro in `$TMPDIR` and put its result in the review brief.
- One case per distinct behavior; a changed limit gets both sides. Test through the module's public interface, never the same check in several files. No seed loops or N×M matrices; keep tests small and fast.

## Waiting

- Wait for a background command through its completion notice, and for a condition with a Monitor `until` loop. Never put `sleep` in front of another command.
- `t3_background_wait` takes `taskIds`, and only IDs of background commands or Monitors you started. Subagent and `delegate_task` results arrive on their own: end the turn.
- A delegated child finishes its own background work (tests, e2e, helpers) before it ends its turn.

## Temp space

- `/tmp` is a small RAM disk. Agent sessions get `TMPDIR=~/.cache/agent-tmp` (on disk, files untouched for 3 days are deleted); never hardcode `/tmp` for checkouts, builds, venvs, images or other large scratch.
- Review or comparison checkouts: `git worktree add` under `$TMPDIR` (or the repo's worktree convention), never a copied repo; remove the worktree (`git worktree remove`) when the review ends.
- Anything that must survive longer than 3 days goes in a named dir under `~/.cache/<project>-<purpose>`, not in `$TMPDIR`.

## Shared instructions

- This file is the authoritative global guidance for both Codex and Claude. `~/.claude/CLAUDE.md` imports it; keep shared rules here instead of copying them there.
- Keep repository `AGENTS.md` files authoritative for project guidance. Use `CLAUDE.md` only as an import or symlink when needed, without duplicating shared content.
- Preserve existing authorization boundaries when delegating, including for external messages, uploads and deployments.
