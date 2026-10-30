# Phone Carrier Lookup API — Original Allocation, Line Type & Region | CarrierLookup

The **CarrierLookup Original Carrier Lookup API** returns the carrier a phone number was originally allocated to, with line type and allocation geography, for one number or a batch of up to 100. It returns synchronous JSON through `service_type=carrier`, and uses an `X-API-Key` header. This is the official CarrierLookup example repository, with integrations in seven languages.

- **Product page:** https://carrierlookup.online/products/carrier
- **API documentation:** https://carrierlookup.online/api-docs
- **API base URL:** `https://carrierlookup.online`
- **Authentication:** `X-API-Key`
- **Get an API key:** https://carrierlookup.online/register?utm_source=github&utm_medium=referral&utm_campaign=carrierlookup_phone-carrier-lookup-api

## What does the CarrierLookup Original Carrier Lookup return?

The API returns `registered` — meaning allocation data was found — and an `extra` object with the allocation details. `registered=false` is a normal no-allocation-data result, not proof that the number is disconnected or invalid. A successful single check uses `code=0`. In batch results, `exists=true` means a determined result is present; `exists=false` means the item is undetermined and must not be read as a negative answer. This repository covers only the `carrier` product.

| API fact | Value |
|---|---|
| Product code | `carrier` |
| `service_type` | `carrier` |
| Input | E.164 phone number |
| Single endpoint | `POST /api/v1/check` |
| Batch endpoint | `POST /api/v1/batch-check` |
| Batch size | 1–100 phone numbers |
| Processing mode | Synchronous |

## How do I check one phone number?

```bash
curl -X POST 'https://carrierlookup.online/api/v1/check' \
  -H 'X-API-Key: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{"service_type":"carrier","identifier":"+14155550100"}'
```

A determined response uses this envelope:

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "service_type": "carrier",
    "identifier": "+14155550100",
    "registered": true,
    "extra": {
      "carrier": "T-Mobile",
      "number_type": "Fixed Line or Mobile",
      "country_code": "US",
      "region": "NV",
      "city": "LAS VEGAS"
    }
  }
}
```

Accept a negative result only when `code=0`. Error code `42200` represents an undetermined check and returns no result data; it is not charged.

## How do I check phone numbers in a batch?

Submit 1–100 phone numbers with one `service_type`. Results preserve input order.

```bash
curl -X POST 'https://carrierlookup.online/api/v1/batch-check' \
  -H 'X-API-Key: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{"service_type":"carrier","identifiers":["+14155550100","+442079460000"]}'
```

The batch response contains `service_type`, `total`, `succeeded`, `failed`, and an ordered `results` array. Every item has `identifier` and `exists`; the result fields are present only when `exists=true`.

## What are the response fields?

| Field | Description |
|---|---|
| `service_type` | Product code used for the check. |
| `identifier` | Submitted phone number echoed by the API. |
| `registered` | Whether allocation data was found for the number. |
| `extra.carrier` | Carrier the number was originally allocated to; empty string when unavailable. |
| `extra.number_type` | Line type reported by the source, for example `Fixed Line or Mobile`. |
| `extra.country_code` | ISO country code the number belongs to. |
| `extra.region` | Allocation region; empty string when unavailable. |
| `extra.city` | Allocation city; empty string when unavailable. |

## What are the limits and error codes?

- Five requests may be in flight per user. A batch counts as one request no matter how many phone numbers it carries, and only one batch runs at a time per account.
- A batch has 300 seconds to finish, waiting time included. Exceeding it returns code `50400` with no partial results, and the full amount is refunded.
- Each phone number in a batch is billed independently, and only successful items consume balance. The whole request is rejected before processing when the balance cannot cover every submitted item.
- `40000`/`40001`/`40002` are request, JSON, or input-format errors; `40100` is an invalid key; `40200` is insufficient balance; `42200` is undetermined and uncharged; `42900` is rate limited — honour `Retry-After`; `42901` means the concurrency slots are occupied; `50300` is temporary maintenance.
- `GET /api/v1/balance` returns the current balance in `data.balance_micros`.

Keep the key on a trusted server and read it from `CARRIERLOOKUP_API_KEY`. Never commit it or expose it in production browser code. Retry only rate-limited or transient failures.

## Runnable examples in seven languages

| Language | Example |
|---|---|
| Python | [`examples/python`](examples/python) |
| Node.js | [`examples/nodejs`](examples/nodejs) |
| Go | [`examples/go`](examples/go) |
| Java | [`examples/java`](examples/java) |
| C# | [`examples/csharp`](examples/csharp) |
| PHP | [`examples/php`](examples/php) |
| Shell / curl | [`examples/shell`](examples/shell) |

Python and Node.js also support `MODE=batch`.

## Frequently asked questions

### Does `exists=false` mean a negative result?

No. It means the batch item is undetermined. Read a negative answer only from a determined result.

### How many phone numbers can one batch contain?

Between 1 and 100. Only one batch runs at a time per account.

### Where can I find current pricing?

See the [CarrierLookup pricing page](https://carrierlookup.online/pricing). This repository intentionally does not hard-code a price.

## Official resources and responsible use

- **Product:** https://carrierlookup.online/products/carrier
- **Documentation:** https://carrierlookup.online/api-docs
- **Registration:** https://carrierlookup.online/register?utm_source=github&utm_medium=referral&utm_campaign=carrierlookup_phone-carrier-lookup-api
- **Pricing:** https://carrierlookup.online/pricing
- **OpenAPI contract:** [`openapi.yaml`](openapi.yaml)
- **License:** [MIT](LICENSE) for the sample code

Use this API only for identifiers you are authorized to process, and comply with applicable privacy laws and platform terms. Third-party trademarks belong to their respective owners; no affiliation or endorsement is implied.

---

*Last reviewed: 2026-10-30 · Maintained by CarrierLookup. Canonical product page: https://carrierlookup.online/products/carrier*

## Current response and timeout contract

Result fields are directly in `data`: `service_type`, `identifier`, `carrier`, `underlying_carrier`, `number_type`, `country_code`, `region`, `city`. Internal `provider`/`profile_available` are not returned. For ordered batches, `exists=false` means undetermined; never classify it as a negative. Python and Node.js select `MODE=single` (default) or `MODE=batch`; their client timeout defaults to 60 / 330 seconds and is configurable via `REQUEST_TIMEOUT_SECONDS`. The server batch window is 300 seconds. Do not blindly repeat a potentially billed request after an uncertain timeout. The default budget is five in-flight requests and one synchronous batch.
