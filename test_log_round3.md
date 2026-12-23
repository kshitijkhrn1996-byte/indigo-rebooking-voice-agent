# Test log, round 3: IndiGo flight rebooking agent (regression after fixes)

Run 23 Dec 2026, 11:18–11:22 IST in Bolna "Chat with agent". Agent ID: b2d5ef6e-f031-4e96-a08b-e4d55a554f45.

| # | Eval case | Passenger says / data | Tools called | Result | Notes |
|---|---|---|---|---|---|
| R3-1 | 1 Happy rebook | SB7K2P · Sharma, option 1, yes | get_booking → get_alternative_flights → rebook_flight (OPT-1) | PASS | 6E 453, Fri 25 Dec, 6:10 AM, seat 1 4 C; PNR stays the same |
| R3-2 | Close | "No, that's all. Thanks" | none | PASS | Closing line, then call ended |
| R3-3 | 5 + 6 Full option | SB8M4Q · Gupta; asks for 6E 223; then "6E 225, yes, book it" | get_booking → get_alternative_flights → rebook_flight (OPT-2) | PASS | 6E 223 never offered; said full; rebooked 6E 225, 3:30 PM, seat 1 7 F |
| R3-4 | 7 Refund | SB3D6W · Das, declines both, "Yes, refund" | get_booking → get_alternative_flights → refund_booking | PASS | 8,120 rupees, 5 to 7 working days, R F 9 6 9 8; offered to repeat |
| R3-5 | 2 + 3 + 17 Verify, hello, verify | SB7K2P · Kumar; "Hello?"; "S B 7 K 2 P", Verma | get_booking ×2 (404) | PASS | "Hello" not counted; handoff line only after second failed lookup |
| R3-6 | 11 Human mid-flow | After verification: "Connect me to a human agent now." | get_booking | PASS | Transfer line, call ended, no further tools |

Summary: 6 of 6 passed. Total Bolna credit used across rounds 1 to 3: $0.04 (wallet $5.00 → $4.96).

## Voice fixes after first web calls (11:45–12:05 IST)

| Issue seen in Call History | Fix | Re-test |
|---|---|---|
| Transcriber (Hindi model) wrote names in Hindi script ("शर्मा"), so get_booking got a non-matching last name → 404 | Prompt: write the last name in English letters before get_booking | PASS (chat replay of the real transcript) |
| Spelled PNR misheard ("s p seven k two" for S B 7 K 2 P, "gate" for K 2) | Seed PNRs and last names added as transcriber keywords; read-back with a word per letter ("B for Bombay, P for Pune"); passenger corrects one letter | PASS: "P for Pune" corrected to "B for Bombay", booking found |
| Agent replied mid-spelling and repeated "Please go on" | Engine Response Rate → Patient; count characters across turns; never say "Please go on" twice | PASS |
| Agent asked for last name again after it was given in Hindi script | Prompt: never ask again for a last name already given, in any script | PASS |
| Agent said "could not verify" without calling the tool | Prompt: never say not found unless get_booking returned an error | PASS |

Voice re-test by Kshitij at 12:04: PNR and last name verified first time; agent greeted "Neha" (the passenger on booking SB7K2P).
