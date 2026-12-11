# Is the endpoint answering? (part 4)

The 20-call burst ran from 17:31:05 to 17:31:06 UTC on 2026-12-11. The shared `trainer-case-selection` metrics below come from the Databricks CLI export sample ending at 17:32 UTC, which covers the burst minute. The rates use the minute counts divided by 60. The latency percentiles are estimates from the cumulative request-latency histogram.

| Number | Value | Unit |
|---|---|---|
| Request rate | 0.183 (11 in the minute) | requests/s |
| Error rate | 0.0167 (one 4XX and zero 5XX in the minute) | errors/s |
| Latency P50 | approximately 10.0 | ms |
| Latency P99 | approximately 44.5 (bucket upper bound 45) | ms |

Three calls were intentionally broken. Call 4 used a wrong token and returned HTTP 401. Call 11 omitted required field `agi_amt` and returned HTTP 400. Call 17 used a deliberately short timeout and received no HTTP response.

**Unbroken calls that failed** — 0 of 17 (0%). [Call records](calls.json)

Verdict: yes

The 0% failure rate is within the 15% limit, and the P99 bucket upper bound of 45 ms is below 30,000 ms. The three calls deliberately sent with invalid settings are excluded from the unbroken-call failure rate. The shared metrics include traffic from other users and can omit failures such as rejected authentication and client timeouts.
