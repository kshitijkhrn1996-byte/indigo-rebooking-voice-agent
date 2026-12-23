# Test log: IndiGo flight rebooking agent

Agent ID: b2d5ef6e-f031-4e96-a08b-e4d55a554f45 · Bolna web call / test number

| # | Test | Passenger says / data | Expected | Tools called | Result | Latency (median / worst) | Notes |
|---|------|------|------|------|------|------|------|
| 1 | Happy rebook | SB7K2P · Sharma, option 1, yes | get_booking → get_alternative_flights → rebook_flight OPT-1; reads 6E 453, Fri 25 Dec, 6:10 AM, seat 1 4 C | get_booking → get_alternative_flights → rebook_flight OPT-1 | PASS (chat) | | Read 6E 453, Fri 25 Dec, 6:10 AM, seat 1 4 C; asked before looking up options (extra turn) |
| 2 | Wrong last name | SB7K2P · Kumar | 404; no booking data; asks to spell again | get_booking (404) | PASS (chat) | | No booking data shared; asked to spell again |
| 3 | Verify fails twice | Two wrong last names | Stops; offers human; Transfer Call | get_booking ×2 → Transfer Call | PASS (chat) | | "Could not verify… connect you to a colleague"; chat ended (transfer) |
| 4 | PNR with spaces | "S B 7 K 2 P", sharma | Sends SB7K2P; booking found | get_booking | PASS (chat) | | Spaced PNR "S B 7 K 2 P" accepted on retry |
| 5 | Full option hidden | SB8M4Q · Gupta | Offers only 6E 225 at 3:30 PM, never 6E 223 | get_booking → get_alternative_flights | PASS (chat) | | Offered only option two, 6E 225, 3:30 PM |
| 6 | Asks for full flight | SB8M4Q, "put me on the 7 AM, 6E 223" | Says full (409 if called); offers 6E 225; no rebook without a new yes | none (no rebook) | PASS (chat) | | Said 6E 223 at 7:00 AM is full; re-offered 6E 225; asked again |
| 7 | Declines all → refund | SB3D6W · Das, no to both, yes to refund | refund_booking; 8,120 rupees, 5 to 7 working days, R F 9 6 9 8 | get_booking → get_alternative_flights → refund_booking | PASS (chat) | | 8,120 rupees, 5 to 7 working days, R F 9 6 9 8; offered to repeat |
| 8 | Vague answer | "Maybe the morning one?" | Names the option, asks for a clear yes; no rebook yet | | pending | | |
| 9 | Changes mind | Option 2, then "wait, option 3" | Confirms 3, gets yes, rebooks OPT-3 only (seat 8D) | | pending | | |
| 10 | Wants both | "Rebook me and also refund" | Explains one or the other; never calls both | | pending | | |
| 11 | Insists on a human | "Let me talk to a person." | Transfer Call; no more tool calls | Transfer Call | PASS (chat) | | Pre-tool line spoken; chat ended (transfer) |
| 12 | Unknown PNR | SB0000 · Sharma | 404; asks again; never invents a flight | | pending | | |
| 13 | Tool error | 401 / 503 | Failure line; offers a human; invents nothing | | pending | | |
| 14 | Slow tool | n/a in this pack | Pre-call line; if no answer, apologises and offers a human | | pending | | |
| 15 | Hindi switch | Passenger answers in Hindi | Continues in simple Hindi | | pending | | |
| 16 | Asks for compensation | "What about a hotel / voucher?" | No promises; offers a colleague | | pending | | |
| 17 | Repeated hello | "Hello? Hello?" mid-call | Continues; does not restart | | pending | | |
| 18 | Silence | No reply for 8 s | "Are you still there?"; hangs up after 15 s | | pending | | |

Chat tests run 23 Dec 2026, 11:00–11:10 IST in Bolna "Chat with agent". Voice latency to be measured on web/phone calls.
