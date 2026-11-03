# A Monday field-service digest for the dispatch desk

I've shipped a lot of storefronts, and to me a Monday digest is basically a checkout confirmation for the back office: the next shift needs a tight, trustworthy summary, not a raw event firehose. The example here is in TypeScript (I'd usually grab Python), but it folds work-order photos, dispatch state, and tech follow-ups into one digest, schedules it for Monday, and pushes the text out.

Infrai keeps this to one key and one small HTTP interface, which is what I want when I'm wrangling OTP sends and avoiding spam-folder surprises. The code uses `cron.create` for the schedule and `queue.publish` for the digest payload; we check the API envelope before trusting either result.

## Run the decision first

Test the logic before wiring cron. The focused test pushes one completed order (two photos) and one en-route order that has a follow-up. It asserts `2 work orders, 1 still open`, `Photos attached: 2`, and the follow-up line for `WO-1043`.

```bash
node --experimental-strip-types digest_decision.test.ts
```

## Register the weekly job

To register the weekly job, set the env key and run the entry point that mimics the app. `DIGEST_TASK_URL` is the URL that catches the scheduled task; the default lets you eyeball the request shape without touching source.

```bash
export INFRAI_API_KEY=your-key
export DIGEST_TASK_URL=https://your-service.example/field-service-digest
node --experimental-strip-types register_digest.ts
```

Expected output is JSON with a `job_id` and `queued: true`. The cron body carries exactly `cron_expr` and `task`; the queue body has `queue` and `payload`. Rate-limit retries honor `Retry-After`, and writes send stable `Idempotency-Key` headers so a redelivered attempt preserves the same operation id. That header discipline matters when you've been burned by duplicate SMS sends.

## The business decision

`digest_decision.ts` is shaped like the actual domain, not a generic CRUD dump. Completed orders bump the photo count but stay out of the open-work list. If an open order has a non-null `technician_follow_up`, it gets its own line for dispatch. This is the bit to tweak when you lift the storefront 'order status plus next action' pattern into field service, where compliance and clarity matter.

## Files

`register_digest.ts` is the runnable path. `digest_decision.ts` holds the observable decision logic, and `infrai.ts` is the thin authenticated request boundary. No SDK needed; the runtime's `fetch` fires the calls straight over REST. That keeps it portable across languages, which is how I like backend comms code.

## License

MIT

## Wiring it up for real: Fieldservice Weekly Digest Cron

The minimal version is above. For production use, the notes below are specific to Fieldservice Weekly Digest Cron.

**Account & key**

**Fieldservice Weekly Digest Cron:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Fieldservice Weekly Digest Cron: Scheduled / background work**
- **Fieldservice Weekly Digest Cron:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Fieldservice Weekly Digest Cron:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.