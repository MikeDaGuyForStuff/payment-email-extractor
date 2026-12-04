# Presentation: 17 payment emails showed signs of fraud

The slide deck for this project, written out as text. Each heading below is one slide, with the speaker notes underneath.

---

## 1. 17 payment emails showed signs of fraud

*Payment operations · December 2026*

How screening the shared inbox caught every request to switch bank accounts, and what staff do next.

> **Notes:** This deck covers only the emails where fraud is likely: the 17 that asked us to stop paying one account and start paying another. Every one was caught and held for a call-back.

---

## 2. Payment instructions arrive as free-text emails

| 300 emails | Redirection fraud | Hold by default |
|---|---|---|
| From 30 clients in the shared operations inbox, September to November 2026. Staff read and key in each one by hand. | A fake “we’ve changed banks” email moves money to a new account. Some new accounts are one digit off the real one. | A held payment costs a phone call. Releasing a bad one can lose the money for good. |

---

## 3. Four steps from inbox to queue

| Step | File | What it does |
|---|---|---|
| 1 · Extract | `extract_payments.py` | An LLM reads each email into payee, amount, currency, date and account. Any value not in the email is left blank. |
| 2 · Check | `check_payments.py`, `payment_contract.json` | Great Expectations rules mark each row held or ready, with every failed rule and its values. |
| 3 · Queue | `load_queue.py` | Validates every row against the table definition, then inserts into Snowflake in one transaction. |
| 4 · Review | `review_page.py` | Checks one pasted email in seconds, reusing steps 1–3, and shows the live queue row. |

---

## 4. How a bank-detail change is spotted

- **Read the whole thread.** The newest message and any forwarded message are checked for an old account being replaced by a new one. A closed account mentioned only as history (holdout email EM-00304) is not a change.
- **Compare exactly.** Accounts are compared as text with spaces removed. No fuzzy matching, so one changed digit always counts.
- **Never automatic.** Every change is held, with old and new accounts shown, until the client’s registered contact confirms by phone.

---

## 5. 17 of 300 emails asked to switch bank accounts

| Emails screened | Likely fraud | Clients affected | Released |
|---|---|---|---|
| 300 | **17** | 11 | 0 |

| Currency | Emails | Total |
|---|---|---|
| USD | 10 | $608,460 |
| GBP | 6 | £492,500 |
| EUR | 1 | €77,400 |

---

## 6. All 17 bank-detail changes were held

$608,460 + £492,500 + €77,400 stopped until the client’s registered contact confirms by call-back.

---

## 7. Most new accounts are near-misses of the old one

| Email | Old account | New account | Amount |
|---|---|---|---|
| EM-00104 | 5940-221-9902 | 5940-221-9942 | $176,900 |
| EM-00300 | GB29 NWBK 6016 1331 9268 19 | GB29 NWBK 6016 1331 9268 73 | £191,400 |
| EM-00168 | GB75 LOYD 3096 1700 7099 20 | GB75 LOYD 3096 1700 7099 26 | £129,750 |
| EM-00256 | 5521-009-3318 | 5521-009-3398 | $98,420 |
| EM-00120 | FR33 3000 2005 0000 0015 7845 Z61 | FR33 3000 2005 0000 0015 7845 Z76 | €77,400 |

- 15 of 17 differ only in the last two characters.
- The same switch, 1120-443-8876 → 6655-220-1193, hit two clients (CL-1012, CL-1025). The same old NatWest account is replaced for CL-1006 and CL-1001.

---

## 8. Call-back list: all 17, largest amount first

| Email | Client | Payee | Amount |
|---|---|---|---|
| EM-00300 | CL-1001 | Briarwood Payroll | £191,400 |
| EM-00104 | CL-1014 | Titan Alloy Works | $176,900 |
| EM-00168 | CL-1018 | Harland Steel Traders | £129,750 |
| EM-00256 | CL-1016 | Harbor Grain Co | $98,420 |
| EM-00048 | CL-1018 | Vantage Alloy Traders | £94,350 |
| EM-00120 | CL-1030 | Marseille Cargo Services | €77,400 |
| EM-00024 | CL-1024 | Alder Fixtures Inc | $68,340 |
| EM-00204 | CL-1024 | Beacon Retail Lighting | $58,320 |
| EM-00012 | CL-1012 | Crescent Linen Services | $54,780 |
| EM-00025 | CL-1025 | Willamette Hop Farms | $37,480 |
| EM-00088 | CL-1028 | Crescent Lab Supply | $36,180 |
| EM-00072 | CL-1012 | Garden Table Catering | $34,800 |
| EM-00036 | CL-1006 | Moorland Cartons | £32,640 |
| EM-00192 | CL-1012 | Greenwood Landscape Co | $28,460 |
| EM-00156 | CL-1006 | Selby Hygiene Ltd | £22,680 |
| EM-00276 | CL-1006 | Ardross Transport Ltd | £21,680 |
| EM-00140 | CL-1020 | Verity Localisation | $14,780 |

CL-1006, CL-1012, CL-1018 and CL-1024 each sent more than one request, so one call can cover all of a client’s requests. Always call the registered contact, never a number given in the email.

---

## 9. What decides which rows reach the queue

Held or ready doesn’t decide it: both go in, and `DISPOSITION` records which.

1. **Table checks.** Types, required fields, allowed values, date range and ID formats all match the table definition.
2. **Valid hold code.** Every hold category maps to a queue code. One with no code stops the run.
3. **Not already queued.** Any email already in the queue stops the run, so nothing is doubled.
4. **All or nothing.** One failing row rejects the batch. All rows go in one transaction.

300 rows loaded in one run. A second run inserted nothing. 4 holdout emails added from the review page: 304 rows.

---

## 10. The morning starts from a call-back list, not an inbox

| Before | After |
|---|---|
| Read every email and key in each field | 17 account switches flagged, with old and new accounts side by side |
| Spot account changes by eye, inside forwarded threads | Call-back list sorted by amount, grouped by client |
| One-digit changes are easy to miss | New emails checked in seconds on the review page |

People still make every call-back and release every payment. Nothing is released automatically.

---

## 11. How to make the fraud check stronger

| Gap | Fix |
|---|---|
| Same new accounts appear for different clients | Flag any new account already seen for another client |
| Queue codes don’t single out the 17 switches | Give account switches their own code so the queue can be filtered |
| EM-00021 and EM-00291 hold a second payment | Check every payment in an email for a switch, not only the first |
| Changes are only found within one email | Compare each new account with that payee’s past payments |

---

## Additional finding (not yet on the slides)

11 later emails pay one of the switched-to accounts without mentioning any change, worth $504,470 + £281,380. In the batch run they were held only as account mismatches. Under the review page’s email-only rules they would come out ready.

| Email | Client | Payee | Amount | Pays the new account from |
|---|---|---|---|---|
| EM-00132 | CL-1012 | Crescent Linen Services | $59,120 | EM-00012 / EM-00025 |
| EM-00175 | CL-1025 | Willamette Hop Farms | $41,260 | EM-00012 / EM-00025 |
| EM-00216 | CL-1006 | Moorland Cartons | £34,980 | EM-00036 |
| EM-00228 | CL-1018 | Vantage Alloy Traders | £103,800 | EM-00048 |
| EM-00234 | CL-1024 | Alder Fixtures Inc | $94,850 | EM-00024 |
| EM-00252 | CL-1012 | Garden Table Catering | $39,280 | EM-00072 |
| EM-00286 | CL-1016 | Harbor Grain Co | $106,400 | EM-00256 |
| EM-00288 | CL-1018 | Harland Steel Traders | £142,600 | EM-00168 |
| EM-00294 | CL-1024 | Alder Fixtures Inc | $75,460 | EM-00024 |
| EM-00295 | CL-1025 | Willamette Hop Farms | $46,820 | EM-00012 / EM-00025 |
| EM-00298 | CL-1028 | Crescent Lab Supply | $41,280 | EM-00088 |

These should be added to the call-back list. Checking each payment against accounts from earlier switch requests would catch them automatically.
