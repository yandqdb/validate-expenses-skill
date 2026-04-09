---
name: validate-expenses
description: Validate a Databricks travel expense report (Chrome River/Emburse PDF) against the Global T&E Policy. Use when the user says "validate expenses", "check my expense report", "expense compliance", "review my T&E", or provides an expense report PDF for review.
---

# Expense Report Validator

Audit a Chrome River / Emburse expense report PDF against the Databricks Global Travel & Expense Policy. Produces a structured compliance report with actionable findings.

## Capabilities

- Verify all CAD/USD currency conversions match a stated FX rate
- Check tip amounts against the 15-20% policy (flag >20%, flag $0 tips that may be missing)
- Enforce per diem meal limits ($75 USD/day for solo travel meals)
- Enforce client entertainment per-person caps ($200 USD/person)
- Flag client meals >$200 total that need VP pre-approval + Gift Request Form
- Validate car rental daily rates (<$60/day) and flag personal-use days not deducted
- Check hotel nightly rates against caps ($250 USD or DB Preferred Rate)
- Detect missing transport expenses by reconstructing the trip timeline
- Verify receipt attachment status and documentation completeness
- Check 90-day submission window compliance
- Flag location/metadata errors on line items

## Inputs

The user must provide:
1. **Expense report PDF** (Chrome River export)
2. **Policy PDF** (optional — default rules in `references/databricks-te-policy-rules.md`)
3. **FX rate** to validate (e.g., "CAD/USD must be 1.42")
4. **Any known concerns** (e.g., "I may have forgotten tips on delivery orders")

## Workflow

### Phase 1: Extract Line Items

1. Read the expense report PDF (all pages)
2. Build a table of every line item with: Item #, Date, Type, USD amount, CAD amount, Location, Merchant, Meal Type (PDMeal/CLMeal), People count, TipAmount, TipPercent, Tag, Business Purpose
3. Note which items are natively CAD vs converted from USD

### Phase 2: FX Rate Verification

For every line item where Disb Amt is in USD and Pay Me Amt is in CAD:
1. Compute `USD amount * stated FX rate`
2. Compare to the reported CAD amount
3. Flag any mismatches (tolerance: +/- $0.02 for rounding)

### Phase 3: Tip Compliance

For every meal line item, check:
1. If TipPercent > 20% — **flag as non-reimbursable** per policy
2. If TipPercent = 0% — **flag as potentially missing** (user may have forgotten to add tip section)
3. If TipPercent is between 15-20% — compliant
4. If TipPercent < 15% but > 0% — note as low but compliant (no minimum requirement)

### Phase 4: Per Diem Meal Limits

1. Group all PDMeal (Per Diem Meal / solo travel meals) by date
2. Sum USD amounts per day (convert CAD items using stated FX rate)
3. Flag any day exceeding $75 USD

### Phase 5: Client Meal / Entertainment Limits

For every CLMeal (Client Meal):
1. Compute per-person cost: total / number of people
2. Flag if per-person exceeds $200 USD
3. Flag if **line item total** exceeds $200 USD — needs VP pre-approval documentation and Gift Request Form attached

Verify each client meal has:
- Total number of attendees listed
- External attendees with names and company
- Business reason stated

### Phase 6: Transport & Lodging

**Car Rental:**
- Daily rate must not exceed $60 USD/day before taxes
- If personal days are mentioned in description, verify the personal portion is deducted
- Intermediate or lower class expected

**Hotel:**
- Nightly rate must not exceed $250 USD (or DB Preferred Rate) before taxes
- Booked via Egencia
- Itemized folio required

**Ground Transport:**
- Taxi/rideshare tips limited to ~15%
- Limo/black car not reimbursable without pre-approval
- Receipts must show to/from info

**Rail:**
- Economy Standard for trips <3 hours; Business class for >3 hours

**Mileage:**
- Verify rate and distance are reasonable
- Check that the date matches the actual travel day

### Phase 7: Missing Expense Detection

1. Reconstruct the trip timeline from dates, locations, and expense types
2. For each day, check:
   - Is there transport to/from airports or client sites? (flights are centrally paid via Egencia — don't flag missing airfare)
   - Are there gaps in ground transport between locations?
   - Were meals claimed for each travel day?
3. Flag any suspicious gaps

### Phase 8: General Compliance

- Verify all items have "Receipt Attached: Yes"
- Check that expense dates are within 90 days of the report submission date
- Flag any location mismatches (e.g., merchant in Canada but location says "United States")
- Verify Economy/Coach class for air travel
- Check baggage: max 2 checked bags reimbursable

## Output Format

```markdown
## FX Rate Check
[PASS/FAIL with details]

## Issues Found
### 1. [Issue Title] (Item #, Date)
[Description, policy reference, recommended action]

## Tip Compliance
[Table of all meals with tip percentages and status]

## Per Diem Meal Limits ($75/day)
[Table by date with daily totals]

## Client Meal Limits ($200/person)
[Table with per-person calculations]

## Missing Transport Check
[Trip timeline with identified gaps]

## Policy Compliance Summary
[Table of all checks with PASS/FAIL status]

## Action Items
[Numbered list of required fixes before submission]
```

## Resources

- `references/databricks-te-policy-rules.md`: Key policy rules and limits

## Examples

### Example: Basic validation
User says: "Validate my expense report against the T&E policy. Report: report.pdf, FX rate 1.42"
Result: Full compliance audit with findings table and action items.

### Example: Quick check with known concerns
User says: "Check my expenses, I think I forgot tips on the Uber Eats orders. report.pdf"
Result: Flags all $0-tip items, validates everything else, highlights the specific concern.
