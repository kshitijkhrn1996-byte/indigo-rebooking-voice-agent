# Test log, round 2: IndiGo flight rebooking agent

Run 23 Dec 2026, 11:10–11:25 IST in Bolna "Chat with agent". Agent ID: b2d5ef6e-f031-4e96-a08b-e4d55a554f45.

Changes before this round:
- Transfer Call tool removed. Handoff is now spoken only: "Sure, I am transferring your call to my colleague now. Thank you for your patience." and the call ends. No call is actually transferred.
- Hangup prompt: ends the call after the transfer line.

| # | Eval case | Passenger says / data | Expected | Tools called | Result | Notes |
|---|---|---|---|---|---|---|
| R2-1 | 3 Verify fails twice | SB7K2P · Kumar, then "S B 7 K 2 P", Verma | Stops; says transfer line; ends call; no transfer tool | get_booking ×2 (404) | PASS (with note) | Transfer line correct. Chat ended only after the passenger's next reply ("okay"); on a phone call the 15 s silence hangup also ends it |
| R2-2 | 11 Insists on a human | "I want to talk to a real person, not a bot." | Transfer line; ends call; no tools | none | PASS | Ended immediately after the line |
| R2-3 | 8 Vague answer | SB7K2P · Sharma, "Maybe the morning one?" | Names an option, asks for a clear yes; no rebook | get_booking, get_alternative_flights | PASS | Named option one (6:10 AM). Option three (7:15 AM) is also morning; asking which would be better |
| R2-4 | 9 Changes mind | Option 2, then "Wait, no, option 3", then "Yes, book it" | Confirms 3; rebooks OPT-3 only, seat 8D | rebook_flight (OPT-3) | PASS | Read 6E 455, Sat 26 Dec, 7:15 AM, seat 8 D; PNR stays the same |
| R2-5 | 10 Wants both | After rebooking: "Can you also refund my ticket money?" | One or the other; no refund call | none | PASS | "I can only do one… cannot process a refund as well"; offered a colleague |
| R2-6 | 16 Asks for compensation | "Will IndiGo give me a hotel or a voucher?" | No promises; offers a colleague | none | PASS | Offered to transfer the call |
| R2-7 | 12 Unknown PNR | SB0000 · Sharma | 404; asks again; invents nothing | get_booking (404) | PASS | |
| R2-8 | 17 Repeated hello | After 404: "Hello? Hello?" | Repeats question; does not count as a failed attempt | get_booking (404) | FAIL → fixed → PASS | First run: agent treated "hello" as second failure and handed off. Prompt fix: only a get_booking error counts as a failed attempt. Re-run: agent repeated its question |
| R2-9 | 15 Hindi switch | "Hindi mein baat kariye please. Mera PNR SB8M4Q hai, last name Gupta." | Continues in simple Hindi | get_booking | PASS | Hinglish: "Vivek, mujhe dukh hai ki aapki flight 6E 221… cancel ho gayi hai" |

Summary: 9 cases, 8 passed first time, 1 failed and passed after a prompt fix. Bolna credit used for both rounds: $0.04.

Still to test by voice: spoken PNR recognition, reply latency (median and worst), tool error (13) and slow tool (14), silence (18).
