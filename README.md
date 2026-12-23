# Bolna × IndiGo: flight rebooking voice agent

Outbound voice agent ("Riya") that calls a passenger whose IndiGo flight is cancelled, verifies the PNR and last name, explains the cancellation, offers up to three flights with free seats, then rebooks on a clear yes or refunds if all are declined. Built on Bolna for the Mesa School MRS #4 AI Assessment Day (mock API and mock data; not affiliated with IndiGo).

- `prompt.md`: the agent's system prompt
- `bolna-tools/airline/*.json`: the four custom tools (get_booking, get_alternative_flights, rebook_flight, refund_booking). The case-study API token is replaced by `<CASE_STUDY_API_TOKEN>`.
- `test_log.md`: eval set and round 1 results
- `test_log_round2.md`: round 2 results
- `test_log_round3.md`: round 3 regression results and voice fixes
- `test_log_brief_coverage.md`: every brief test and rule, with status and open gaps

Stack: Deepgram nova-3 (STT) · Gemma 4 26B on Bolna, temperature 0.2 (LLM) · ElevenLabs Turbo v2.5 (TTS) · Spoken handoff to a colleague (no live transfer).

No Bolna API key is stored in this repository.
