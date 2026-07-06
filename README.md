# boostance-ai-sms-setter
AI-powered SMS lead qualification and appointment booking system built with n8n, Supabase, Twilio, and Claude/GPT.
# Boostance — AI SMS Lead Qualification & Appointment Booking

AI-powered SMS conversation system that qualifies inbound marketing leads and books appointments automatically — built to replace the manual work of a sales development rep (SDR).

## The Problem

Businesses running Meta ad campaigns generate leads faster than a human sales team can follow up. Slow response times kill conversion rates, and manually qualifying every lead (checking budget, timeline, decision authority) before booking a call wastes hours of staff time daily.

## The Solution

Boostance engages every new lead within seconds via SMS, has a natural back-and-forth conversation to qualify them, and books a meeting directly into the business owner's calendar with zero human involvement for qualified leads, and automatic handoff to a human when needed.

## Features

- 🤖 Natural SMS conversations powered by Claude/GPT
- 📋 Automatic extraction of 6 key qualification data points (pain points, budget, timeline, authority, motivation, current tools)
- 📅 Conversational appointment booking with real-time calendar availability
- 🔁 Full conversation history and audit trail
- 🚨 Smart human handoff (negative sentiment, complex questions, high-value leads)
- 🌐 Built for multilingual markets (English + Quebec French)

## Tech Stack

- Automation > n8n
- Database > Supabase (Postgres) 
- SMS > Twilio 
- AI/LLM > Claude / GPT-4 
- Calendar > Google Calendar API 
- CRM Integration > GoHighLevel (webhook) 

## Architecture

*(Diagram image coming in /docs)*

## Project Status

🚧 In active development — building in public. Follow progress on [X: @techsteph].

## Roadmap

- Database schema design
- n8n webhook + lead ingestion
- Conversational AI engine
- Qualification logic
- Calendar booking integration
- Human handoff triggers
- Quebec French localization
- Testing suite (10+ simulated conversations)
- Full documentation

## Setup

Coming soon — full setup guide will be added to `/docs` as the build progresses.

## License

MIT
