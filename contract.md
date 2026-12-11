# The call's contract (part 3)

`get_score` sends one case in the endpoint's `dataframe_split` format. The payload includes the ordered column names and one row of matching values.

## Fields in

All twelve fields are required, in this order.

1. `filing_status`
2. `wages_amt`
3. `taxable_interest_amt`
4. `other_income_amt`
5. `total_income`
6. `agi_amt`
7. `deduction_amt`
8. `deduction_missing`
9. `total_tax_amt`
10. `withholding_amt`
11. `tax_to_agi`
12. `deduction_to_agi`

## Back on success

On HTTP 200, the function returns the first entry in the JSON response's `predictions` array, a `yes` or `no` relative risk indicator.

## Back on failure

The function returns `no score now` for a refused call (HTTP 401 or 403), a bad request (HTTP 400), or a request timeout (no HTTP status received). The request uses a 30-second timeout.
