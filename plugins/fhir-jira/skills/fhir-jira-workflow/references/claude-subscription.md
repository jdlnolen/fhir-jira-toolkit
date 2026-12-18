# Claude subscription startup

Use this guidance when the host invokes Claude Code for an authorized worker
or review. It does not require Claude for every operation or grant permission
to send data, edit files, accept workspace trust, or change billing settings.
The installing user's task scope, model choices, host approvals and any stricter
explicit cost or research protocol still apply. When already running inside
Claude Code, do not launch another session merely to check allowance.

## Check the route on the authorized host

Resolve the installed Claude Code executable, inspect its version/help, and
use its supported read-only `claude auth status --json` command. Use the
platform's supported host approval path: a sandbox can hide host credentials.
A sandbox signed-out result is inconclusive until checked on that same host.
Reuse a matching receipt only within this task and execution host.

Report only safe authentication fields, such as logged-in state, authentication
method, provider and subscription type. Check provider/API credential overrides
by presence only; never print their values, tokens or raw account metadata.
Before a model request, verify the effective first-party `claude.ai`
subscription route and that the intended task-owned process can be supervised.
Authentication proves neither model entitlement nor remaining included usage.

Use a task-owned session in the actual authorized workspace, with ordinary
permissions and only the required context/tools. Exclude secrets, environment
files and unrelated private material. Confirm destination authority separately
from workspace trust and host approval. Leave unresolved trust or permission
prompts pending; never accept them for the user or move directories to evade
them. A confirmed signed-out host follows the installing user's sign-in or
route-choice rule. A failed host check remains unknown, not signed out.

Inspect the installed CLI's actual behavior when selecting controls. For
example, a mode that disables OAuth/keychain access, such as `--bare` in
versions that document that behavior, cannot establish this subscription route.

## Missing usage telemetry does not block a bounded attempt

For an otherwise authorized bounded subscription attempt, remaining-allowance
percentages and cost-status readings are optional. Report them as unknown when
unavailable and proceed with the scoped task once route, trust, permission and
host checks pass. Do not require `/usage`, a model-specific meter, a browser
visit or proof of a disabled credit setting merely to start. Do not skip an
otherwise authorized Claude review solely because those readings are absent.
Disclose those precise unknowns and the account-level paid-continuation caveat
before the attempt; this disclosure is not an extra approval or meter gate.

Use the installing user's requested model and supported effort controls, and
keep the attempt within the task's scope and existing time/turn/retry limits.
Choose a reasonable task-owned bound if none is set; this needs no new user
decision solely to select a bound.
Verify task receipt and report requested versus served model/effort when
observable. An unavailable or rate-limited usage endpoint establishes only
that the meter query failed; it does not establish an inference limit.

Do not enable paid continuation, Fast mode, API fallback or usage credits.
Do not change accounts, credentials, providers, permissions or persistent
settings. A subscription login does not prove charge-free execution:
already-enabled account-level paid continuation can consume credits after an
included limit. If observed configuration or a provider response shows that a
paid route or paid continuation would be used, stop that route and preserve
the task for an independently authorized alternative. Do not claim unknown
allowance or credit state is known or safe.

## Respond to an actual failure without losing the work

Send the scoped task once after the applicable checks pass. Do not resend
after unknown delivery. Any permitted retry retains the original budget and
requires checking the task-owned process and receipt first. An actual
provider-reported included-usage limit, or the user's explicit confirmation
of that limit, can trigger the installing user's authorized Codex fallback.
This fallback requires applicable user/host authority for the same task scope;
the plugin does not grant it. Unknown usage alone cannot trigger it. Do not
wait for a reset, select a paid option or switch Claude models to evade the
limit.

Keep authentication, trust/permission denial, network, context and model-access
errors distinct from quota exhaustion. Diagnose the observed failure rather
than relabeling it. Missing telemetry never clears a stricter explicit hold.
A denied underlying operation remains denied on every route; an independently
authorized local alternative must omit any denied external transfer.

Before transferring ownership, stop only the task-owned writer and its tools
and verify that they no longer write. Preserve the scoped diff, tracker or
review state, evidence, pending decisions, completed checks and remaining
budget. Verify the authorized fallback model and controls; keep one writer
and do not restart the old writer when its allowance resets. If authority,
route, model or writer cessation is unresolved, preserve that specific blocker.

Record the check time, safe route evidence, precise unknowns, requested and
observed model, task receipt, actual failure class and next action in the
existing ignored task cache or private run record outside the distributable
plugin; keep it unstaged. Do not add account identifiers or raw authentication
or usage logs to source, reports or PRs.

This policy adapts the public
[Helm Claude preflight contract](https://github.com/jdlnolen/helm-orchestrator/blob/16c89aefe494189b5b5f771e34b40bbd1016cb19/skills/model-handoff/references/claude-preflight.md)
verified on 2026-12-18. The reference is provenance, not a runtime dependency.
