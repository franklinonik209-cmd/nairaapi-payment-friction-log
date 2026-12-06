# Failure Modes: How AI API Payments Actually Die

A companion to [evidence-log.md](evidence-log.md), the public dataset of developers' own reports of being unable to pay for AI APIs (42 counted rows, first published Nov 30, 2026).

The evidence log proves the pain exists. This matrix names it. The 42 rows collapse into **12 distinct failure modes**. Each mode names the layer where the payment actually dies, what the developer sees, and the design answer: what a payment rail has to do so that this mode cannot happen on it.

Every mode below is traceable to named entries in the evidence log. No mode is invented and no count is inflated.

## The matrix

| # | Failure mode | Log entries | Tier | Where it dies | What the developer sees | The design answer |
|---|---|---|---|---|---|---|
| FM-01 | Card declined, no reason given | 1, 2, 13, 19a/b, 26 | API + subscription | Bank / issuer, opaque | "Card declined" with no decline code the user can act on; the bank often says it never saw an attempt | A local rail the user already trusts (bank transfer / UPI) instead of a card attempt; the balance shown in local currency before the call |
| FM-02 | $0 international limit on local-currency cards | 8 (structural), 2 | API | Issuer limit, structural | Every funded card fails; virtual and prepaid cards refused outright by providers | Pay in local currency by bank transfer; no card in the path at all (open-banking pay-as-you-go, airtime / USSD top-up) |
| FM-03 | RBI e-mandate block on auto-recharge | 3, 5, 7, 15 | API | Regulation x merchant setup | `payment_intent_unexpected_state`, 404 on /confirm; the bank's letter: the merchant is "non-compliant with the new RBI guidelines"; provider staff admission in-thread on its 3DS / e-mandate setup | No recurring mandate in the product: a prepaid local balance, topped up when the user chooses; nothing auto-debits |
| FM-04 | 3DS passes, then fails anyway | 4, 9, 10, 12 | API | Processor (Stripe-side) after bank approval | OTP passes, the bank approves, then "Your payment couldn't be processed" | No 3DS in the path: a local transfer confirms in the user's own banking app |
| FM-05 | 3DS-pass-then-loop | 22 | API | Merchant verification loop | Authentication succeeds in the bank app, the site restarts verification in a loop, ends "could not be verified"; self-resolved after weeks, cause never established. Spend named: $5-10 | No verification loop to enter: balance credit is a ledger event on receipt of a transfer, not a card-verification flow |
| FM-06 | Paid-but-not-credited | 16, 25 | API | Provider billing ledger | Payment successful, credits never added; a support case, "several days" | The balance is the product's own ledger, credited on transfer receipt and visible per key; a crediting failure is the operator's bug to fix in hours, not a provider ticket |
| FM-07 | Zero-value verification auth | 29 | Subscription trial (flagged) | Processor x local minimums | Checkout sends a 0-value auth; Indian systems require a minimum amount, so cards return "Declined" and UPI generates no QR code | No zero-value auth: the first transaction is a real, user-chosen top-up amount |
| FM-08 | Billing-page lockout | 30 | Subscription / business (flagged) | Provider account state | Workspace deactivated for a failed seat payment; the owner, holding a valid funded card, cannot reach the billing page at all (402s, redirects) | No deactivation by billing state: a zero balance pauses calls, it never locks the account or the billing surface; budget capping that degrades, never locks |
| FM-09 | Double-charge on retry | 31 | API | Processor retry handling | "We couldn't process your payment" on confirm; retrying charges twice for one credit purchase | Idempotent top-up crediting: one transfer reference credits once, by construction |
| FM-10 | Automated card blocklist, split verdict | 32 | API | Provider risk system | The same card works for the consumer subscription and is blocked for API credits, permanently unless reissued; no failed attempt visible on the card side | The split cannot occur: one balance and one ledger for every model and tier served; no card risk system sits between the user and their balance |
| FM-11 | Stripe-side pre-bank block | 37 | Subscription (flagged) | Processor, before the bank | The checkout approve endpoint returns {"result":"blocked"} immediately; the bank is never asked; swapping cards cannot fix it | No third-party checkout gatekeeper: the rail is a domestic transfer to a domestic account |
| FM-12 | Prepaid-migration billing lockout | 40 | API | Provider billing system bug | Balance positive after a prepaid migration, API still disabled "due to a bug in the billing system"; critical work blocked | Balance and access are the same ledger read: positive balance means calls flow; there is no second billing state to disagree with it |

## Counts, honestly

- 12 distinct failure modes across 42 counted rows. FM-01 to FM-05 are the original wedge: card and rail failure before or during payment. FM-06 to FM-12 are a second family the log found as it grew: the payment succeeds, or the balance is positive, and the provider's own billing state still blocks the developer.
- That second family is the sharper finding. It cannot be fixed by a better card, a virtual dollar card, or a different bank, because the card is not where it dies.
- Tier split (from the log's Wedge Intensity Score): 71% API / 29% subscription. Every mode above except FM-07, FM-08 and FM-11 has at least one API-tier instance.
- Spend named in the underlying log: still only 2 of 42 rows ($10 attempt / $5 charged, entry 15; $5-10, entry 22). The matrix inherits that thinness. It maps modes; it does not claim spend.

## Method and limits

- Public posts only, under the same rules as the evidence log: no private groups, no scraping behind logins, no contact with the people in the dataset.
- This is a growing harvest, not a census. The evidence log's stated target is 50 sourced complaints with 10 naming a spend. That target is not met yet, and this matrix will be updated as new batches land.

## Who maintains this

The NairaAPI project, which is building one API key for frontier models with payment in naira. The gateway is in free beta: get a capped beta API key at https://onikanglobal.com/nairaapi.html#beta

## License

Dataset text is released under CC BY 4.0 (see LICENSE). Quoted posts remain the words of their authors, included with source links in the evidence log for documentation.
