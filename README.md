# HaalChaal - daily voice check-ins for parents who live alone

Theme: Everyday access for all (also Healthcare access)

A son or daughter sets up HaalChaal once: parent's name, medicines and times, an ongoing problem to follow up, which checks to run (BP, mood, requests), call times and a nearby emergency contact. HaalChaal then calls the parent twice a day and talks in Hinglish, asking exactly what the family set up. The parent never types or taps after answering. The family sees every call on a dashboard and gets an instant alert if the parent says something like "gir gayi" or "seene mein dard".

Live demo: https://ayuk03.github.io/haalchaal/

## Run

    docker compose up

Open http://localhost:8080 in Google Chrome and allow the microphone. No API keys or .env file needed.

## Try it
1. Family setup: click "Fill example (Rahul sets up for Maa)", then "Save and schedule calls".
2. Parent's phone: click Answer and reply in Hindi/Hinglish after the beep ("haan le li", "nahi bhool gayi", "150 by 90", "main gir gayi"). Or use "Demo: normal call" / "Demo: emergency". Decline logs a missed call.
3. Family dashboard: today's status, active alerts with call buttons, requests, medicine table, full call history with transcripts, voice notes to the parent (dictate with Wispr Flow), alert history.

## Voice flow (generated from the family's setup)
Greeting on behalf of the child > child's note (if any) > each medicine by name and time > follow-up on the ongoing problem > sleep, dizziness, chest pain > BP reading with read-back confirmation > mood > requests > spoken summary and goodbye.

## When things go wrong
- Silence or noise: apologise and repeat; after 2 tries ask a yes/no version; then mark "unclear" (never "taken").
- Impossible BP values are rejected; every reading is read back for confirmation.
- Hindi, English and Hinglish in Devanagari or Roman script are understood.
- Emergency words at any step stop the call and alert the child and the nearby contact. A large MADAD button is always visible.
- "Baad mein" reschedules the call; a declined call is logged and the child is informed.
- Every call, transcript and alert is stored permanently; alerts are resolved, never deleted.

## Tech
Single-page HTML/JavaScript, Web Speech API (hi-IN speech recognition and browser speech synthesis), localStorage, served by nginx via Docker Compose. Built by voice using Wispr Flow.

## Production roadmap
Real outbound phone calls via a telephony provider, natural Indian-language voices, an LLM for open conversation, WhatsApp summaries and alerts for the family.
