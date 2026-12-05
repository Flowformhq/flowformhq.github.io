# Outbound Webhooks & HMAC Signatures

FlowForm dispatches real-time outbound webhooks upon every completed form submission, enabling downstream pipelines (CRMs, Slack, Discord, internal databases, or microservices).

---

## Webhook Architecture & Retries

Outbound webhooks are queued and dispatched with:
- **Retries**: up to 6 attempts. If the target returns a non-2xx status or times out, FlowForm retries after 10 s, 1 min, 5 min, 30 min and 2 h. Every attempt is recorded in the delivery log, where an admin can retry a failed delivery by hand. Retries need a real queue (`QUEUE_CONNECTION=database` or `redis`); with `sync`, a delivery is tried only once. Redirects are not followed, so a 3xx counts as a failure. A `410 Gone` from a subscription's target deletes that subscription without retrying, and a subscription is disabled after 50 consecutive failures.
- **HMAC-SHA256 signatures**: `X-FlowForm-Signature-256` signs the timestamp and the body, so you can reject replayed requests. The older `X-FlowForm-Signature` signs only the body and is kept for compatibility.
- **Idempotency**: `X-FlowForm-Delivery-Id` stays the same across retries of one delivery. Store it and ignore duplicates.

---

## Webhook Headers

| Header | Description |
| :--- | :--- |
| `Content-Type` | `application/json` |
| `User-Agent` | `FlowForm-Webhook/1.0` |
| `X-FlowForm-Event` | `form.submission` for the form's webhook URL, `submission.created` for webhook subscriptions (API, Zapier, n8n). Also in the body's `event` field |
| `X-FlowForm-Submission-Id` | Submission UUID |
| `X-FlowForm-Delivery-Id` | Stable ID for this delivery; the same on every retry |
| `X-FlowForm-Timestamp` | Unix timestamp of the attempt |
| `X-FlowForm-Signature-256` | `t=<timestamp>,v1=<hex HMAC-SHA256 of "<timestamp>.<raw body>">` (recommended) |
| `X-FlowForm-Signature` | Hex HMAC-SHA256 of the raw body (legacy, no replay protection) |

Signatures are only sent when the form or subscription has a webhook secret.

---

## Signature Verification Examples

Always verify against the **raw request body** exactly as received. Re-serialising parsed JSON changes the bytes (key order, escaping, whitespace), and the signature won't match. Reject timestamps older than a few minutes.

### Node.js / Express
```javascript
const crypto = require('crypto');

// app.post('/hooks/flowform', express.raw({ type: 'application/json' }), handler)
function verifyFlowFormWebhook(rawBody, header, secret, toleranceSeconds = 300) {
  const parts = Object.fromEntries((header || '').split(',').map((p) => p.split('=')));
  const timestamp = Number(parts.t);
  if (!parts.v1 || !timestamp || Math.abs(Date.now() / 1000 - timestamp) > toleranceSeconds) return false;

  const expected = crypto.createHmac('sha256', secret).update(`${parts.t}.${rawBody}`).digest('hex');
  const a = Buffer.from(parts.v1, 'hex');
  const b = Buffer.from(expected, 'hex');
  return a.length === b.length && crypto.timingSafeEqual(a, b);
}

// verifyFlowFormWebhook(req.body /* Buffer */, req.get('X-FlowForm-Signature-256'), process.env.FLOWFORM_WEBHOOK_SECRET)
```

### Python / FastAPI
```python
import hashlib, hmac, time

def verify_flowform_webhook(raw_body: bytes, header: str, secret: str, tolerance: int = 300) -> bool:
    parts = dict(p.split("=", 1) for p in header.split(",") if "=" in p)
    if not parts.get("t", "").isdigit() or "v1" not in parts or abs(time.time() - int(parts["t"])) > tolerance:
        return False
    expected = hmac.new(secret.encode(), parts["t"].encode() + b"." + raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(parts["v1"], expected)

# raw_body = await request.body(); header = request.headers["x-flowform-signature-256"]
```

### PHP
```php
$header = $_SERVER['HTTP_X_FLOWFORM_SIGNATURE_256'] ?? '';
$payload = file_get_contents('php://input');
parse_str(str_replace(',', '&', $header), $parts);

$fresh = isset($parts['t']) && abs(time() - (int) $parts['t']) <= 300;
$expected = hash_hmac('sha256', ($parts['t'] ?? '').'.'.$payload, $webhookSecret);

if ($fresh && hash_equals($expected, $parts['v1'] ?? '')) {
    // Verified FlowForm submission payload
}
```
