# AI Voice Agent

An AI receptionist that answers phone calls for small businesses. It speaks with callers in a natural voice, collects their details, and books, reschedules or cancels appointments.

I built it in 2026 for Luda, the company I co-founded, as one of our first products. I taught myself to build it using Claude Code and Cursor.

The code is private. This repo is a walkthrough of what it does and how it's built. Demo available on request.

https://github.com/user-attachments/assets/80db8b63-4183-485b-a933-f1543b4b64c6

## What it does

- Holds a natural conversation and lets callers interrupt
- Checks calendar availability before offering a time
- Books, reschedules and cancels appointments
- Confirms the details with the caller before booking
- Saves a recording, transcript, summary and outcome for each call

## How it works

1. **The call comes in** through a Twilio phone number.
2. **Live audio** is handled by Twilio ConversationRelay, with Deepgram for speech to text and ElevenLabs for the voice.
3. **The reply:** Claude decides what to say, or triggers an action such as checking a time.
4. **Actions** run through n8n workflows connected to Google Calendar.
5. **After the call,** Claude writes a summary, and the call recording is saved in Supabase.

## Stack

Python, FastAPI, Twilio ConversationRelay, Deepgram, Claude API (Haiku), ElevenLabs, n8n, Google Calendar, Supabase, AWS (originally DigitalOcean)

Built with Claude Code and Cursor.

## What I learned

- **Speed shapes everything on a phone call.** Every step can add a delay, and callers will notice pauses quickly, so response time drove my model and provider choices.
- **Know when to stop building it yourself.** I first built the live audio streaming and interruption handling manually, then decided to use Twilio ConversationRelay for both.
- **Language models don't always follow the format.** Claude sometimes mixed spoken text with the instructions meant for the system, so the app has to be taught to separate them and get tested before anything is said aloud.
- **Selling AI to small businesses is a trust problem.** The hardest part was convincing business owners to let it speak to their customers.

## Status

A portfolio demo since Luda wound down in December 2026.

[davsimps.com](https://davsimps.com) · [LinkedIn](https://linkedin.com/in/davsimps)
