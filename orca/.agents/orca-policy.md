# Ting Zhou's Orca orchestration preferences

These defaults apply to supervised Orca work. The user's current instructions
and existing authorization take precedence. Orca's version-matched orchestration
guide owns runtime mechanics and the safety floor; `tracer-bullet-delivery` owns
the delivery loop; this file owns roles, model choice, capacity, recovery and
cleanup. Keep project rules and run state in their own homes.

## Delivery

Run every ticket and milestone through `tracer-bullet-delivery`
(`~/.agents/skills/tracer-bullet-delivery/SKILL.md`); it pulls in the four
`principle-*` skills beside it at their triggers. In a supervised Run, the
coordinator's single Orca review replaces `/code-review`.

## Workers

A worker needs this section and "Delivery"; the rest is for the coordinator.

- Ask the coordinator through Orca `ask` and raise blockers there; never open
  a local user prompt. Anything from another worker reaches you through the
  coordinator.
- You own your slice's branch through implementation, fixes and verification.
  Edit another worker's branch only after the coordinator transfers it to you.
- Start helper workers only when the Task brief allows it. They count toward
  capacity and settle before your `worker_done`.
- Put scratch data in `<worktree>/.tmp/`, or in `$TMPDIR` when it has to live
  outside the worktree. Leave `.scratch/` to the repository's issue tracker.
  The dotfiles `git` package ignores `.tmp/` globally; on a host without it,
  if `git status` lists `.tmp/`, add it to the file
  `git rev-parse --git-path info/exclude` prints.
- Your `worker_done` lists every artifact you left outside the worktree, with
  its host, path or resource ID, purpose and whether it can be deleted, or
  states that there are none.

## Coordinator

The coordinator is a flagship model (see "Model and harness designations") in
the session holding the Run, created with `run-create` or bound with `run-use`,
inside an Orca terminal. It owns the goal, short briefs, sequencing, user
communication, acceptance and recovery. It scopes slices, makes routine
technical decisions, clarifies interfaces, corrects brief errors and triages
findings itself. It dispatches substantial implementation and investigation to
workers, one owner per coupled slice, and carries everything that passes
between workers.

- **One coordinator per Run.** A handoff names the Run, open Tasks,
  checkpoints, outstanding cleanup and this policy's path. The new session
  binds it only after the old one stops coordinating.
- **Async human supervision.** Proceed with reversible execution choices in
  the authorized scope and show the result. Ask for unresolved product choices,
  material scope changes and actions requiring permission. A demo checkpoint
  provides evidence without creating an automatic wait for the owner to reply.

A valid `worker_done` settles Orca bookkeeping. The coordinator accepts the
slice after inspecting the change, its independent review and direct evidence.
Keep source-ready, runtime-verified and deployed states distinct.

## Review and model routing

- **One independent review per ticket.** Use a fresh flagship session that
  neither wrote nor advised on the change, from the other model family than the
  implementer when one is eligible. High effort is the default; raise it for a
  concrete difficulty. A second reviewer needs a named reason.
- **Escalate the question.** A hard design issue, an unresolved credible
  defect or repeated failure may justify one scoped advisor, including a
  frontier model. State the question and the expected output.
- **Contract corrections.** When a test or brief proves wrong and intent is
  settled, the coordinator approves the owner's evidence-backed correction and
  records the reason for the reviewer. Product changes go to the user.
- **Route by capability and availability.** Workhorses implement; flagships
  coordinate and review. When the preferred model is unavailable, take the
  next capable eligible one; when a whole tier is unavailable, move its work up
  a tier. Preserve reviewer independence and the quota gates below.
- **Verify the launch.** Compare `launch.effective` with `launch.requested` and
  confirm that the turn started. Prompt acceptance alone proves no execution.
  For ZCode, `--terminal` launches and harnesses without effort control, set
  and confirm the selection in the harness itself. Record only verified state.
- **Use Orca for supervised workers.** Follow its version-matched guide for
  dispatches, messages and recovery. Each self-contained brief names the goal,
  permitted scope, observable acceptance, runtime check, relevant skills with
  their paths, and `~/.agents/orca-policy.md` with an instruction to read its
  "Delivery" and "Workers" sections. Give remote workers an absolute path they
  can read, or embed those sections and the skills.

### Checkpoints and reporting

The first checkpoint shows the milestone sketch and the first slice's brief;
work continues without waiting for a reply. Each report says what the human
can now try, the evidence for it, remaining limitations and the next
observable outcome. Keep a resumable checkpoint at meaningful transitions,
including the current owner, head, evidence, outstanding cleanup and next
action. Keep enough coordinator quota to answer workers and supervise recovery.

## Cleanup and external artifacts

1. **Contain.** Keep generated files (dependencies, virtual environments,
   caches, build output, `.tmp/` scratch) inside the owning worktree, so
   removing the worktree removes them.
2. **Record what escapes.** The coordinator keeps a cleanup record in the Run
   checkpoint, outside disposable worktrees, and merges each worker's reported
   artifacts into it before releasing the worker. Each entry gives the host,
   path or resource ID, owning Task, purpose, and cleanup action or retention
   reason. Typical entries are `$TMPDIR` files, bundles and transfer copies,
   remote staging directories, caches the Run created outside a worktree, and
   Docker containers, images, networks and volumes, which survive checkout
   removal. Mark pre-existing shared locations as shared rather than
   Run-owned. Carry open entries through retries and handoffs.
3. **Delete only what the Run owns, by explicit path.** Confirm each path is
   generated, disposable and free of tracked files (`git status`,
   `git clean -ndX`); remove a symlink, never its shared target. Ignored files
   can still hold credentials or local data. For Docker, establish ownership
   from the record or Compose project labels and check volume contents first;
   global pruning is outside routine cleanup. Shared caches, releases, backups,
   user data and credentials keep their own retention rules. Routine removal
   needs no approval; ask when ownership is uncertain or user data may be
   involved.
4. **Keep evidence until acceptance.** Preserve checkpoints and evidence until
   the slice is accepted; move lasting validation summaries into the ticket or
   PR before deleting scratch.
5. **Close the record.** At Run completion every entry is verified removed on
   its host or retained with an owner and next cleanup point. Recheck
   `git status` in affected checkouts; removing worktrees alone does not close
   the record. Report what remains, any dependency reinstall needed, and
   deleted sizes separately from measured free-space change.

For a workspace cleanup the user asks for, apply the same checks to generated
files in every package directory, not only the repository root: `.tmp/`,
dependency directories, virtual environments, build output, caches and
generated package metadata. Preserve source and local configuration.

## Capacity and concurrency

- Check remaining usage before a parallel wave: `orca account list --json`
  (`result.rateLimits`) for Claude and Codex, and ZCode's Usage stats for GLM.
- Quota limits every model except the local cluster, which is limited only by
  concurrency. Spend paid quota where a cheaper tier cannot do the work, and
  give every paid session a fresh, narrowly scoped brief rather than a long
  running context.
- Fable, Opus and Sonnet share one Claude subscription; Astra, Sol and Terra
  share one ChatGPT subscription. The coordinator draws on the one its flagship
  runs on. Keep at most one or two heavy Claude workers running at once, and
  leave headroom on both subscriptions for the coordinator and ticket reviews.
  Put workhorse work on the local cluster first, within its cap, and on GLM.
  Sonnet and Terra are workhorses alongside them, not only fallbacks, while
  their subscription passes its usage gate. Check the gate in
  `orca account list --json` before each Sonnet or Terra start:
  - Sonnet (Claude): more than 40% of the five-hour window remaining
    (`rateLimits.claude.session.usedPercent` below 60).
  - Terra (ChatGPT): at least 20% of the weekly window remaining
    (`rateLimits.codex.weekly.usedPercent` at most 80).

  When a gate fails, start no new workhorse on that subscription; running ones
  finish their Task. If the window the gate needs is not reported, the gate
  fails until it is.
- **Local models: at most 4 concurrent requests.** This limit covers
  GLM-5.3Flash-EXL3 and any future model (e.g. Deepseek V4.1 Flash 1017)
  served from the homelab cluster, counted across every Run and session using
  it, helpers included. Beyond 4, prefill becomes extremely slow and the
  service can hang. Orca does not enforce this limit, so the coordinator does:
  count active local workers before each start and keep further local Tasks
  waiting until a slot frees. A worker that issues parallel requests
  (subagents, parallel tool calls) counts once per concurrent request. Give the
  local cluster fresh tasks rather than a large existing session, because cold
  prefill of a big context is slow.

## Worker failure, rescue and fallback

The coordinator runs this procedure; a worker that has hit a limit often cannot
report anything itself. Orca's recovery reference
(`references/recovery-and-cleanup.md`) owns proof of failure, stopping,
abandoning, retrying and its three-start breaker.

1. **Classify the failure.** Quota exhaustion, a provider or server error with
   quota still available, and an agent crash or stall each have a different
   response. A server error with quota available is an availability failure:
   do not consume a quota reset to troubleshoot it.
2. **Preserve the work.** Keep the Dispatch, its worktree and the work
   checkpoint: what is done, what remains, and the paths involved.
3. **Recover in place when possible.** For an exhausted GLM quota, run the GLM
   procedure below and resume the same Dispatch; recovering in place is not a
   retry. For an exhausted Claude or Codex quota, wait for the reset when the
   timing allows.
4. **Otherwise retry on the next model.** Once Orca's reference establishes
   that the attempt failed or stopped, retry the Task on the next eligible
   model with the checkpoint in its brief. When the breaker fails the Task,
   report it to the user.
5. **Stand down the old worker.** Send it an explicit stand-down, and after any
   Orca restart read every retained worker terminal before launching paid or
   persistent steps.
6. **Record the outcome** in the run's checkpoint: the recovery result or the
   reason for the fallback.

### GLM quota recovery before fallback

When a GLM/ZCode worker hits a usage limit, the coordinator:

1. Preserves the current session, Task/Dispatch and work checkpoint.
2. Uses native computer use to open the ZCode app's Usage stats and refresh the
   quota status, checking both the five-hour and weekly quota and reset
   controls.
3. Uses an available existing reset applicable to the exhausted quota before
   handing the task to another model. The user has authorized using these
   resets; purchasing additional resets requires separate authorization.
4. Refreshes Usage stats and verifies that an actual GLM request succeeds, then
   resumes the preserved work. A successful UI click alone is insufficient.
5. Falls back only when no applicable reset is available or the reset does not
   restore usage. If computer use cannot establish availability, it reports
   that limitation rather than claiming that no resets remain.

## Model and harness designations

"Latest" means the newest model the harness offers at launch; the examples
below were current in November 2026.

- Frontier models, in preferred order. Use one for a named hard question or an
  explicit owner request:
  1. Latest Fable via Claude Code (e.g. Fable 5.1).
  2. Latest Astra via Codex (e.g. GPT 6 Astra).

- Flagship models, in preferred order. The coordinator and each ticket
  reviewer use one of these:
  1. Latest Opus via Claude Code (e.g. Opus 5.5).
  2. Latest Sol via Codex (e.g. GPT 6.1 Sol).

- Workhorse models. The first four can run side by side; Sonnet and Terra only
  while their subscription passes its usage gate in "Capacity and
  concurrency":
  1. Local model on Ting's homelab DGX Spark cluster via omp (e.g.
     Deepseek V4.1 Flash 1017 under the vllm provider). It has no quota but low
     concurrency: respect the 4-request cap above and prefer fresh tasks.
  2. Latest GLM at max effort via ZCode (e.g. GLM 5.3).
  3. Latest Sonnet via Claude Code (e.g. Sonnet 5.5). It draws on the Claude
     subscription coordination and review need.
  4. Latest Terra at xhigh effort via Codex (e.g. GPT 6.1 Terra). It draws on
     the ChatGPT subscription coordination and review need. It also suits work
     the local cluster cannot take, such as taking over a large existing
     session.
  5. Stopgap only: latest DeepSeek Flash via omp or dsh-tui (deepseek-harness),
     because it bills per API call.
