# Live Field HQ Autonomous Agent — Architecture

## Purpose

Build a separately scheduled, durable business agent for Live Field HQ. It must continue operating when no ChatGPT conversation is open, preserve its state between runs, and report verified activity.

## Current foundation (verified in repository)

- This repository already contains a Cloudflare Worker entry point in `src/worker.js`.
- The Worker has an authenticated admin area and JSON/MCP APIs.
- Gmail OAuth and Gmail read/send functions already exist in `src/core.js`.
- The KV-backed business and money ledger is implemented in `src/money.js`.
- The KV-backed progress/task log is implemented in `src/progress.js`.
- The current Worker entry point exports `fetch`; no scheduled-event handler was present in the inspected entry point.
- No Wrangler configuration or deployment workflow was found at the repository root paths inspected. Deployment configuration must be confirmed before implementation/deployment.

## Proposed architecture

1. **Scheduler — Cloudflare Cron Triggers**
   - Invoke a Worker scheduled handler on a conservative cadence.
   - Use a durable job queue and a lease/lock in KV so overlapping runs cannot duplicate work.
   - Keep daily report generation separate from more frequent inbox checks.
   - Persist run timestamps, outcomes, retry counts and errors.

2. **State — existing Cloudflare KV initially**
   - Store prospect records, consent state, pipeline status, job checkpoints, run logs and report snapshots.
   - Keep money records in the existing ledger; never infer cash balances from sales pipeline values.
   - Consider D1 later if relational querying, auditability or multi-user reporting requires it.

3. **Gmail adapter — existing OAuth implementation**
   - Read inbox/sent mail and associate replies with known prospect threads.
   - Respect Gmail labels and the connected account's existing access boundaries.
   - Classify replies into interested, not interested, opt-out, referral, question or unknown.
   - Never send marketing automatically. Create drafts or surface a recommended response for review unless the Founder explicitly authorizes a narrow sending policy.
   - An opt-out suppresses further marketing to that address.

4. **Agent decision loop**
   - Load current business state, open tasks, prospect history and latest email events.
   - Choose only actions within a strict policy allowlist.
   - Record evidence and source IDs for every material conclusion.
   - Save a checkpoint before ending each run.
   - Use a model-provider adapter for language reasoning. No provider or paid API key is assumed to be available; API usage must remain disabled until the Founder approves a provider, key and spending limit.

5. **Reporting and alerts**
   - Generate a daily report from stored evidence and connected data.
   - Separate verified facts, estimates, proposals and unknowns.
   - Alert on a positive lead, customer reply requiring attention, opt-out, system failure or approval-required action.
   - Deliver reports through an explicitly configured notification channel. Do not assume ChatGPT can initiate a normal chat message.

## Safety and approval boundaries

The agent may research, classify, draft, organize records, update its own internal task state and prepare reports.

It must not, without explicit Founder approval:
- send prospect/customer emails or messages;
- make purchases, incur paid API/hosting charges or change subscriptions;
- initiate payments, transfers, investments or other financial transactions;
- sign agreements, accept orders, quote binding terms or make commitments;
- publish public claims, offers or customer-facing content.

Routine internal processing is allowed. Any external side effect must pass a policy gate and be logged.

## Security requirements

- Keep OAuth tokens, API keys and secrets in Cloudflare Worker secrets/KV encryption; never commit them.
- Use least-privilege Gmail scopes where practical; separate read-only monitoring from send capability if the OAuth design is revised.
- Authenticate admin and agent endpoints; verify signatures on inbound webhooks if introduced.
- Apply rate limits, idempotency keys, bounded retries, input validation and audit logging.
- Do not put full email bodies or personal data in public logs.
- Provide a kill switch that pauses all agent jobs without disabling the existing Live HQ application.

## Implementation sequence

### Phase 0 — Foundation and deployment discovery
- Confirm Cloudflare account, Worker name, KV bindings, environment and deployment path.
- Confirm which notification destination the Founder wants.
- Confirm a model provider and a maximum monthly API budget before enabling LLM calls.
- Confirm the current repository deployment workflow and test command.

### Phase 1 — Safe scheduler skeleton
- Add a scheduled-event handler and cron configuration on this feature branch only.
- Add durable job locks, run history, retries and a kill switch.
- Add offline tests proving idempotency and that scheduled runs do not send mail or spend money.

### Phase 2 — Read-only Gmail monitoring
- Poll for new messages, persist message/thread IDs and classify replies.
- Maintain a prospect consent/suppression ledger.
- Test against mocked Gmail responses before any live rollout.

### Phase 3 — Agent reasoning and internal actions
- Add a provider adapter only after explicit API and budget approval.
- Permit research summaries, pipeline updates, draft creation and task planning.
- Require approval for external communications and financial/legal commitments.

### Phase 4 — Reports and controlled deployment
- Generate evidence-backed daily reports and event alerts.
- Deploy only after tests, security review and Founder approval of required secrets/configuration.
- Roll out in read-only mode first, then expand permissions deliberately.

## Current blockers

- Cloudflare deployment/configuration access is not available through the connected tools inspected in this session.
- No approved model API provider/key or spending cap has been supplied.
- No external notification destination has been selected.
- The exact Cloudflare Worker and KV production bindings must be verified before deployment.

## Status

Architecture documented on branch `feature/livefieldhq-autonomous-agent`. No production code has been deployed, no services purchased, no emails sent and no financial transactions made.
