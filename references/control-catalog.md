# Cost Control Catalog

Choose controls that bound the specific billing meter. Prefer multiple independent layers.

## Prevent

- Authenticate mutation and generation endpoints.
- Validate cost-bearing inputs on the server.
- Allowlist source domains, models, formats, sizes, and batch counts.
- Separate public reads from privileged cache-fill or generation writes.
- Make workflow state transitions acyclic and explicit.
- Use least-privilege credentials with service and resource scope.

## Contain

- Apply per-request work limits and streaming byte limits.
- Apply per-IP, principal, tenant, feature, and global rate limits.
- Use daily application limits on tokens, events, bytes, messages, and objects.
- Use distributed idempotency and single-flight control.
- Cap concurrency at the expensive side effect.
- Configure maximum queue deliveries and dead-letter handling.
- Add circuit breakers (automatic stops) and kill switches for each paid provider.
- Serve a degraded cached or static mode when a paid dependency is disabled.

Rate limits and total-usage limits solve different problems. A steady request rate can still exceed a monthly application limit. A low monthly limit can still allow a damaging one-minute burst.

## Detect

- Alert on spend rate and usage units, not only invoice total.
- Alert on derivative signals: calls per user action, writes per job, retry ratio, fallback ratio, cache-miss ratio, bytes per request, and unique objects per hour.
- Compare short and long windows to catch step changes.
- Attribute usage by feature, tenant, route, job type, model, and environment.
- Send alerts through a channel that does not depend on the failing service.

An alert without a named responder, a response deadline, and a stop control is not a control.

## Stop

- Verify whether the provider offers a true hard cap, delayed action, notification only, or no cap.
- Test automatic stops in a test environment, with authorization.
- Protect stop and resume operations with strong authentication and audit logs.
- Define who can accept downtime versus continued spend.
- Make recovery explicit: reconcile queues, deduplicate side effects, rotate compromised keys, and re-enable features gradually.

Verify applicable controls against current documentation and the deployed settings. Separate the operations counted toward a threshold from the ones blocked when it fires.

- [Cloudflare](cloudflare-workers-checklist.md#workers-and-durable-objects-spending-limits) — verify each product separately, including any AI Gateway policies.
- [Vercel Spend Management](https://vercel.com/docs/spend-management) — check the budget scope and production pause setting. Team and project budgets can pause production after a delay. Product and organization budgets have no built-in pause. Check storage and AI Gateway key usage separately.
- [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-controls.html) — check action targets, permissions, and manual approval. For [Bedrock blocking](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-action-block-bedrock.html), verify which member accounts the policy covers and account for running jobs. Check eligibility and recovery conditions separately for an [AWS Settings project spend limit](https://docs.aws.amazon.com/accounts/latest/reference/create-spend-limit.html).
- [Google Cloud budgets](https://docs.cloud.google.com/billing/docs/how-to/budgets) — distinguish alerts-only budgets from a [spend cap](https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps) for one eligible service in one project. Include billable overages during enforcement, persistent resources, and automatic resumption at the next period.

## Calculate the loss bound

Every bound needs an explicit window. The default window runs from first exploitation through detection and shutdown. Also state the per-billing-cycle bound when it differs.

For each meter, use the tightest verified bound that covers the actor and window. Count shared limits once and add charges outside their scope separately. Split the window at resets that replenish any allowance.

1. Remaining allowance under a hard cap for covered charges only.
2. Global application limit on billable units × maximum cost per unit.
3. (Global request rate limit × time until shutdown + extra burst allowance) × maximum cost per request.
4. Maximum principal count × maximum spend per principal, only if principal creation is bounded.
5. (Initial backlog + maximum new jobs) × maximum attempts per job × maximum cost per attempt, if retries and new arrivals are both bounded.
6. Storage or object limit × unit cost × retention.

A rate limit that is enforced per region, colo, or instance is not a global limit. Multiply it by the number of enforcement points. A bound that depends on a human stop holds only if a named responder can execute it within the window.

For a delayed automatic stop, estimate additional exposure if the threshold is reached during the window.

`remaining amount to threshold + peak covered spend rate × delay from crossing to enforcement + residual charges`

Include reporting lag in the delay. Count in-flight work and excluded meters once, including any costs after the block. If enforcement can fail or the delay has no verified maximum, use an independent bound or report `unbounded/unknown` alongside the estimate.

## Verify controls

Use observable behavior:

- the N+1 request is rejected before the paid call;
- duplicate delivery produces one paid side effect;
- a poison job reaches the dead-letter destination;
- the circuit breaker opens and serves degraded mode;
- a provider budget notification or action fires in a test environment;
- usage dashboards and internal counters agree within an explained delay;
- stopping service A does not leave storage, replicas, or queues growing.

Before you run fault injection, a load test, or a poison-message test, follow the test procedure in the Boundaries section of `SKILL.md`: get authorization, use a test environment, and write the abort condition. A test account that is billed at production prices still needs a spend limit.

Exercise failure paths, not only successful requests. In the test environment, make the downstream dependency fail repeatedly. Observe whether retry count, delay, dead-letter routing, circuit breaking, and billing side effects match the design. A retry that stops during a normal run has not proved that it stops under persistent failure.
