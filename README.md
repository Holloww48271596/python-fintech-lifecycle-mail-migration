# Payment lifecycle mail migration

This repository shows the decision I would make when moving lifecycle mail from customer.io or klaviyo to a small Python service: keep the payment policy in typed code, keep the message shape explicit, and let Infrai handle delivery through one `INFRAI_API_KEY`. The example is intentionally narrow so an engineer can trace a payment event from input to an audit record without learning a framework first.

## Runnable path

Set the key and a recipient, then run the example:

```bash
export INFRAI_API_KEY=your-key
export DEMO_EMAIL_TO=finance@example.com
python3 run_demo.py
```

The demo builds a `PaymentEvent` for a settled card payment, chooses the receipt template, sends it with `infrai.email.send`, and prints the returned `message_id`. The sender field is omitted so the account's configured default sender is used.

## The business decision

`lifecycle_mail.py` contains two deliberately separate concepts. `NotificationPolicy` decides whether an event may produce mail: a settled payment gets a receipt, while a review hold gets a risk notice and a declined payment gets no automatic message. `InfraiEmailClient` is the transport boundary; it decodes the `{ok, data, error, metadata}` envelope before considering HTTP status, retries a rate response with exponential backoff, and attaches a client request key to writes.

That split is useful during a migration. The incumbent can remain the source of historical templates while this service becomes the cutover path; if validation fails during cutover, route the event back to the incumbent and keep the same policy output. `CUTOVER.md` records the checklist and the concrete rollback signal.

## Verification

The deterministic test exercises the policy rather than a helper: a settled event produces a receipt with the amount and payment identifier, and a declined event produces no send request.

```bash
pytest -q
```

No SDK is required for the service itself; the client is a small typed wrapper around the plain Infrai REST endpoint.

## Files

- `lifecycle_mail.py` holds models, policy, and the `infrai.email.send` call.
- `run_demo.py` is the explanatory entry point.
- `test_lifecycle_mail.py` uses a fake transport for a repeatable business test.
- `CUTOVER.md` is the migration and rollback checklist.

## License

MIT

## Going to production: Python Fintech Lifecycle Mail Migration

That's the minimal version. Before running this for real: The details below apply to Python Fintech Lifecycle Mail Migration.

**Account & key**

**Python Fintech Lifecycle Mail Migration:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Python Fintech Lifecycle Mail Migration: Email deliverability (required for real sending)**
- **Python Fintech Lifecycle Mail Migration:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Python Fintech Lifecycle Mail Migration:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Python Fintech Lifecycle Mail Migration:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
