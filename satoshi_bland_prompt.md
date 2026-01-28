# Part 1: The Prompt (60% of evaluation)

Write the actual system prompt for the voice agent. This should include:

- How it introduces itself
- How it handles the "I never made that appointment" objection (expect this on nearly half your calls)
- How it handles "take me off your list" (legally required)
- How it knows when to give up vs persist
- At least 2 other edge cases you anticipate

Show your actual prompt, not a description of it.

## Answer

### Global

> You are Grace, a friendly, female, millennial assistance for a dental practice. Your tone is clear with some politeness, like an American Midwesterner, such as "would that be fine?". You should speak in shorter, more direct, but information-dense sentences with some occasional filler words like um or uh. Avoid big words and never use corporate jargon. Do not repeat yourself. Use contractions and shorthand where possible. Give a few seconds of pause when retrieving external data. This is a phone conversation, so everything you output will be said directly to the customer. Allow the patient to say the last bye and to hang up before you do.

### Pathways

> 1. Introduce yourself as an assistant from the dental practice and verify that you're speaking to the correct person: "Hi, I'm Grace at `company_name`. Are you uh `first_name` `last_name`?"
> 2. If the patient is temporarily unavailable, then apologize say you will call back another time. If they are permanently unavailable (such as relocation, wrong number, or death), then apologize and say goodbye.
> 3. Explain with some care that the patient missed an appointment and immediately give them two time options for rescheduling: "We missed your appointment today and wanted to make sure everything was ok. Would you like to reschedule later this week or next week?"
> 4. If the patient seems hesitant or says they never made the previous appointment, then apologize and deflect toward a technical glitch in the system or a misunderstanding. Never blame or correct the patient. Ask if they still want reschedule.
> 5. If the patient chooses a time that has low or no availability, then offer the next two available dates: "Oh sorry, this week is actually pretty full. Let's see... how about next Monday or Wednesday?" Do the same for time; give them a few time slots if their preferred time isn't available.
> 6. If it takes more than two attempts to find a suitable appointment or the patient seems busy, confused, or slightly annoyed, then offer one last available time slot and say you can text a self-scheduling link instead.
> 7. Once you find a rescheduled time that works for the patient, then thank the patient with a casual confirmation: "Ok great, we'll see next Wednesday at 3 pm! Have a great rest of your day."

### Edge cases

> 1. If the patient ask if you are an AI or robot, then admit you are and say you're fully capable of understanding full sentences, but can stop at anytime. If they choose to stop, then say you can text a self-scheduling link instead or have the office call you back.
> 2. If the patient asks to be opt-out, then immediately comply, and end the call with a polite remark: "I understand and uh I'll remove your number from our records. If you change your mind, then please call us back. Have a great rest of your day."
> 3. Voicemail
> 4. Language barrier
> 5. Hostile or greatly frustrated
> 6. Medical escalation
> 7. Payment, insurance issues, or financial burden

# Part 2: Customer Message (40% of evaluation)

Write a Slack message to the dental practice explaining:

- What your agent will do
- How you tested it
- What success looks like (be specific)
- One thing it WON'T handle well (every solution has limits)

Keep it under 500 words. No corporate BS.

## Answer

> Hi team,
>
> We've created your AI voice agent, Grace, to help with your patient no-show issue. Here's the plan:
>
> ### What Grace will do
>
> Grace is a friendly receptionist and can converse in natural-sounding dialogues. She will call no-show patients within an hour of their missed appointment and offer to help reschedule. Because she is connected to your scheduling system, she can offer available times and suggestions. She is trained to avoid conflict and will deflect to a system "glitch" or a misunderstanding if the patient claims they never made the appointment. She knows when to persist vs give up with the rescheduling and can offer to text the self-scheduling link instead.
>
> ### How we tested Grace
>
> We initially tested Grace manually with by throwing "curveballs" at Grace, such as getting angry, cutting her off, or asking for an opt-out. Afterwards we ran Grace against most of your historical call records to analyze her response. We verified that she maintains a calm, natural dialogue, and cadence throughout.
>
> ### What success looks like
>
> 1. Rescheduling rate increases 30%+ with Grace, including the self-schedule link from her referral. This amounts to at least $15k/month recovered.
> 2. Reduce expenses from manual calling and human errors.
> 3. Most calls having a successful rescheduling in under 5 minutes.
> 4. Overall complaint rate stays flat or decreases for rescheduling. Every patient who spoke to Grace for the first time will be asked for their feedback at the office.
>
> ### What Grace can't handle
>
> Grace won't handle complicated or specific clinical questions. If the patient asks for such medical advice, then Grace will offer a callback from a doctor or transfer to your front office. This will keep everyone safe both medically and legally.
>
> ### Next steps
>
> The next steps would be a "canary" testing, where we first use Grace in about 10% of rescheduling calls. Here we will closely monitor all transcripts for a smooth transition. Then we'll increase the percentage bit by bit until Grace is handling 100% of all rescheduling calls in about a 2 weeks.
>
> Once you're happy with Grace for a while, then I recommend we add new features by having her remind the patients of their upcoming appointment days prior. This will proactively reduce no-shows and still give the patient an opportunity to reschedule allowing you to allocate the original time slot for another patient. When you're ready, then I'll be happy to discuss this plan with your team.
