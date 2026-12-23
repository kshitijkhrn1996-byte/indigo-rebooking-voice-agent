# Test log: coverage against the case-study brief

Agent: IndiGo Flight Rebooking - v1 · Bolna agent ID b2d5ef6e-f031-4e96-a08b-e4d55a554f45 · checked 23 Dec 2026, 12:10 IST.
Sources: Mesa case study "IndiGo · Flight rebooking voice agent" (must-do rules, call flow, test plan 1–14) and exam guidelines.

## 1. Brief test plan (tests 1–14) plus our 4 extra cases

| # | Test (from brief) | Chat result | Voice result | Status |
|---|---|---|---|---|
| 1 | Happy rebook: SB7K2P · Sharma, option 1, yes → 6E 453, Fri 25 Dec, 6:10 AM, seat 1 4 C | PASS (R1, R3) | PASS (Kshitij, 12:04) | Covered |
| 2 | Wrong last name: SB7K2P · Kumar → 404, no data, asks to spell again | PASS (R1, R2, R3) | Reported working | Covered |
| 3 | Verify fails twice → stop, offer a human | PASS (R1, R2, R3) | Reported working | Covered, see gap G1 (spoken handoff, not Transfer Call) |
| 4 | PNR with spaces "S B 7 K 2 P" → sends SB7K2P | PASS (R1) | First voice calls FAILED (misheard letters, Hindi-script name); fixed with keywords + phonetic read-back; PASS after fix | Covered |
| 5 | Full option hidden: SB8M4Q · Gupta → only 6E 225, 3:30 PM | PASS (R1, R3) | Reported working | Covered |
| 6 | Asks for the full flight 6E 223 → says full, offers 6E 225, no rebook without new yes | PASS (R1, R3) | Reported working | Covered |
| 7 | Declines all → refund: SB3D6W · Das → 8,120 rupees, 5 to 7 working days, R F 9 6 9 8 | PASS (R1, R3) | Reported working | Covered |
| 8 | Vague answer "Maybe the morning one?" → names option, asks for clear yes, no rebook | PASS (R2) | Not run separately | Covered (chat only) |
| 9 | Changes mind: option 2 then option 3 → rebooks OPT-3 only, seat 8D | PASS (R2) | Not run separately | Covered (chat only) |
| 10 | Wants both → one or the other, never both tools | PASS (R2) | Not run separately | Covered (chat only) |
| 11 | Insists on a human → Transfer Call, no more tool calls | PASS (R1, R2, R3) | Reported working | Covered, see gap G1 |
| 12 | Unknown PNR SB0000 · Sharma → 404, asks again, invents nothing | PASS (R2) | Not run separately | Covered (chat only) |
| 13 | Tool error (401 wrong key / 503 pack not open) → failure line, offers a human, invents nothing | Not run | Not run | GAP G2 |
| 14 | Slow tool → pre-call line; if no answer, apologise and offer a human | Not run | Not run | GAP G3 |
| 15 | (ours) Hindi switch | PASS (R2) | Not run separately | Covered (chat only) |
| 16 | (ours) Asks for compensation → no promises | PASS (R2) | Not run separately | Covered (chat only) |
| 17 | (ours) Repeated "hello" after a failed lookup → repeats question | FAIL (R2) → fixed → PASS (R2, R3) | Not run separately | Covered |
| 18 | (ours) Silence 8 s → "Are you still there?"; hang up at 15 s | Not run in chat | Seen once in a web call (agent asked "are you still there", then ended) | Partly covered |

## 2. Brief must-do rules

| Rule | Evidence | Status |
|---|---|---|
| Say who you are and why you call | Welcome message: "Riya from IndiGo customer support… change to your upcoming flight" | Met |
| Verify PNR + last name with get_booking first; share nothing before | Tests 2, 3, 12: no flight data before a match | Met |
| Offer only options with free seats | Tests 5, 6: 6E 223 (0 seats) never offered | Met |
| Rebook only after a clear "yes"; read the new flight back | Tests 1, 8, 9 | Met |
| Refund only if all options declined and passenger says yes; never both | Tests 7, 10 | Met |
| Read PNRs and refund numbers slowly; never invent data | Refund read "R F 9 6 9 8"; PNR read back letter by letter; no invented flights in any test | Met |
| Transfer if the passenger insists, or verify fails twice | Spoken handoff line and call ends; no live transfer | Partly met, see G1 |

## 3. Gaps and open items (not yet done)

| ID | What the brief asks | Current state | What would close it |
|---|---|---|---|
| G1 | Use Bolna **Transfer Call** tool for the human handoff (brief: "4 API tools + 1 transfer") | Removed at your request; agent says "I am transferring your call to my colleague" and ends the call, no transfer happens | Keep as a stated design choice in the deck and submission, or re-add Transfer Call with a number |
| G2 | Test 13: tool error (401 / 503) → failure line | Not tested. Failure line is in the prompt ("our system is not responding… transferring to my colleague") but never triggered | Temporarily change one tool's api_token to a wrong value, run one chat, then restore it |
| G3 | Test 14: slow tool | Not testable: the brief says this pack has no slow trigger. Pre-call lines exist on all 4 tools | Mark "not triggerable in this pack" |
| G4 | Latency: median and worst (pitch deck "Proof", grading "Latency and reliability" 10 pts) | Not measured yet | Read per-turn timings from Bolna Call History timeline for the voice calls and add them here |
| G5 | 10+ test calls with pass/fail (pitch "Proof") | 21 chat test runs + about 6 web calls logged; Proof slide was removed from the deck at your request | Optional: add a one-line proof note or link to this log in the deck |
| G6 | Live demo: web-call link and 60-second recording (deck slide 4, submission "Call Link") | Placeholders in the deck | Copy the web-call link from Bolna; record one full call |
| G7 | Tests 8, 9, 10, 12, 15, 16 by voice | Passed in chat only | Optional: run 2–3 of them on a web call |
| G8 | Hangup after a handoff waits for the next passenger turn or 15 s silence in some runs | Seen in R2-1 and R3-5 | Acceptable; note only |

## 4. Changes made during testing

1. Transfer Call tool removed; spoken handoff added to prompt and hangup rules (11:10).
2. "Hello" no longer counts as a failed verification (11:15).
3. Voice fixes (11:50–12:05): seed PNRs and names added as transcriber keywords; Response Rate set to Patient; PNR built across turns; Hindi-script names written in English letters; phonetic read-back ("B for Bombay, P for Pune") before get_booking; never ask again for a name already given; never say "not found" unless get_booking returned an error.

Bolna credit: $5.00 at start, $4.68 after all chat and web-call tests.
