# Saathi Call - a daily voice companion for elderly parents living alone

Theme: Everyday access for all (also Healthcare access)

Saathi "calls" an elderly parent, talks in Hindi/Hinglish, checks medicines, pain, sleep, BP and mood, takes spoken requests, and raises an instant alert on words like "gir gayi" or "seene mein dard". The child sees a daily summary, requests and alerts on a dashboard.

Live demo: https://ayuk03.github.io/saathi-call/

## Run

    docker compose up

Open http://localhost:8080 in Google Chrome and allow the microphone. No API keys or .env file needed.

## Try it
- Parent tab > Answer: speak Hindi after each question (e.g. "haan le li", "nahi bhool gayi", "150 by 90", "main gir gayi").
- Demo buttons play a scripted normal call and an emergency without a microphone.
- Child tab: status, summary, 7-day timeline, requests, alerts, transcript, and "Note for Saathi" (delivered on the next call).

## Voice flow
Greeting > message from child (if any) > sugar tablet > BP tablet > follow-up on yesterday's pain > sleep, dizziness, chest pain > BP reading with read-back confirmation > mood > requests > spoken summary and goodbye.

## When things go wrong
- Silence, noise or low recognition confidence: apologise and repeat; after 2 tries ask a yes/no version; then mark "unclear" (never "taken").
- Impossible numbers (e.g. 150/900) are rejected and asked again; every BP reading is read back for confirmation.
- Mixed Hindi, English and Hinglish, in Devanagari or Roman script, are understood.
- Emergency words at any point stop the call and alert the family. A large Madad (help) button is always visible.

## Tech
Single-page HTML/JavaScript, Web Speech API (hi-IN speech recognition and Hindi speech synthesis), localStorage, served by nginx via Docker Compose. Built by voice using Wispr Flow.

## Production roadmap
Real outbound phone calls via a telephony provider, Indian-language speech models, an LLM for open conversation, and WhatsApp summaries for the child.
