# Original Carrier Lookup API | CarrierLookup

Find the carrier a number was originally allocated to, with line type and location. This is the official CarrierLookup example repository for synchronous single and multi checks (up to 100 numbers per request), with runnable clients in seven languages.

- **API documentation:** https://carrierlookup.online/api-docs
- **API base URL:** `https://api.carrierlookup.online`
- **Authentication:** `X-API-Key` header
- **Get an API key:** https://carrierlookup.online/register?utm_source=github&utm_medium=referral&utm_campaign=carrierlookup_phone-carrier-lookup-api
- **Pricing:** https://carrierlookup.online/pricing

## Products in this repository

| Product | Code | How it runs | Input | Product page |
|---|---|---|---|---|
| Original Carrier Lookup | `carrier` | Synchronous (single or multi) | phone number (E.164) | https://carrierlookup.online/products/carrier |

## Original Carrier Lookup (`carrier`)

Find the carrier a number was originally allocated to, with line type and location.

### Single check — `POST /api/v1/check`

```bash
curl -X POST "https://api.carrierlookup.online/api/v1/check" \
  -H "X-API-Key: sk_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{ "service_type": "carrier", "identifier": "+12025550101" }'
```

**Result returned**

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "service_type": "carrier",
    "identifier": "+12025550101",
    "carrier": "T-Mobile",
    "underlying_carrier": "",
    "number_type": "Fixed Line or Mobile",
    "country_code": "US",
    "region": "OH",
    "city": "AKRON"
  }
}
```

**No result**

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "service_type": "carrier",
    "identifier": "+12025550102",
    "carrier": "",
    "underlying_carrier": "",
    "number_type": "",
    "country_code": "",
    "region": "",
    "city": ""
  }
}
```

| Field | Type | Description |
|---|---|---|
| `carrier` | string | Carrier the number was originally allocated to. Not the current carrier after porting. |
| `underlying_carrier` | string | Underlying carrier, filled only when it differs from the allocated carrier; empty when not found. |
| `number_type` | string | Line type; empty when not found. |
| `country_code` | string | ISO country code the number belongs to. |
| `region` | string | Allocation region; empty when not found. |
| `city` | string | Allocation city; empty when not found. |

### Multi check — `POST /api/v1/batch-check`

Send 1–100 numbers with one `service_type`. Results keep the input order and each item is billed on its own.

```bash
curl -X POST "https://api.carrierlookup.online/api/v1/batch-check" \
  -H "X-API-Key: sk_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{ "service_type": "carrier", "identifiers": ["+12025550101", "12345"] }'
```

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "service_type": "carrier",
    "total": 2,
    "succeeded": 1,
    "failed": 1,
    "results": [
      {
        "identifier": "+12025550101",
        "exists": true,
        "carrier": "T-Mobile",
        "underlying_carrier": "",
        "number_type": "Fixed Line or Mobile",
        "country_code": "US",
        "region": "OH",
        "city": "AKRON"
      },
      {
        "identifier": "12345",
        "exists": false
      }
    ]
  }
}
```

| Field | Type | Description |
|---|---|---|
| `identifier` | string | Valid numbers are normalized to E.164. Invalid numbers retain the submitted value and return exists: false. |
| `exists` | boolean | Whether this number produced a result. false means the format was invalid, the result was undetermined, or the check failed; when false, none of the fields below are present. |
| `carrier` | string | Carrier the number was originally allocated to. Not the current carrier after porting. |
| `underlying_carrier` | string | Underlying carrier, filled only when it differs from the allocated carrier; empty when not found. |
| `number_type` | string | Line type; empty when not found. |
| `country_code` | string | ISO country code the number belongs to. |
| `region` | string | Allocation region; empty when not found. |
| `city` | string | Allocation city; empty when not found. |

`exists: false` means the item has no result (invalid format, undetermined or failed). Never read it as a negative answer.

## Limits, timeouts and errors

- **5 requests in flight per user.** Single and multi checks share this limit; a multi request counts as one request. Only one multi check per account runs at a time.
- **Timeouts:** 60 seconds for a single check, 300 seconds for a multi check. A timed-out multi check fails as a whole and is refunded in full.
- Undetermined results return HTTP `422` with code `42200` and are not charged.
- `GET /api/v1/balance` returns the balance in USD micros (`data.balance_micros`, 1,000,000 = USD 1).

| Code | Meaning |
|---|---|
| `40000` | Unsupported service type or conflicting request fields |
| `40001` | Invalid JSON body |
| `40002` | Invalid number |
| `40100` | Missing or invalid API key |
| `40200` | Insufficient balance |
| `42200` | The number could not be determined at this time; no data, not charged |
| `42900` | A usage quota is exhausted, or there are too many unfinished orders |
| `42901` | All five in-flight slots are busy, or a multi check is already running; not charged, honor `Retry-After` |
| `50303` | At capacity right now; not charged, retry after `Retry-After` seconds |
| `50400` | Did not finish within its timeout; not charged |
| `50300` | Validation service maintenance |

Do not blindly repeat a request after an uncertain client-side timeout; check your balance or task first.

## Runnable examples in seven languages

Every client reads the key from `CARRIERLOOKUP_API_KEY` and supports `MODE` = `single`, `batch`.

| Language | Folder | Run |
|---|---|---|
| Python | [`examples/python`](examples/python) | `python3 client.py` |
| Node.js | [`examples/nodejs`](examples/nodejs) | `node client.js` |
| Go | [`examples/go`](examples/go) | `go run .` |
| Java | [`examples/java`](examples/java) | `java Client.java` |
| C# | [`examples/csharp`](examples/csharp) | `dotnet run` |
| PHP | [`examples/php`](examples/php) | `php client.php` |
| Shell / curl | [`examples/shell`](examples/shell) | `./client.sh` |

`examples/numbers.txt` contains reserved example identifiers that only show the file format. Use your own authorized list.

## Frequently asked questions

### Does `exists: false` mean the account does not exist?

No. In a multi check it means that item produced no result. Only a determined answer such as `registered: false` is a negative.

### Where is the price?

See the [CarrierLookup pricing page](https://carrierlookup.online/pricing). This repository does not hard-code prices.

## Official resources and responsible use

- Documentation: https://carrierlookup.online/api-docs
- Registration: https://carrierlookup.online/register?utm_source=github&utm_medium=referral&utm_campaign=carrierlookup_phone-carrier-lookup-api
- Pricing: https://carrierlookup.online/pricing
- OpenAPI contract: [`openapi.yaml`](openapi.yaml) · Machine-readable facts: [`product.json`](product.json) · [`llms.txt`](llms.txt)
- License: [MIT](LICENSE) for the sample code

Process only identifiers you are authorized to check and follow applicable privacy laws and platform terms.

---

*Last reviewed: 2026-11-30 · Maintained by CarrierLookup.*
