# How I’d Pitch 6 Real Freelance Jobs With 12 GitHub Repos (Free Kit)

On December 25, a clothing store offered $700 to build an AI support agent. A fleet software company offered $400 and explicitly banned LLMs and AI APIs.

I’d open both pitches with a test the client can grade in ten seconds.

Can the bot tell day 14 from day 15? Can the invoice parser catch a $5 mistake without quietly rewriting the bill?

[Open the free toolkit](https://luckybb668.github.io/freelance-kit/) for six pitches you can adapt, 57 rows of practice data and a calculator that tells you how much time a job can afford. You can also download everything from [GitHub](https://github.com/luckybb668/freelance-kit).

I matched six recent Upwork briefs with 12 GitHub projects that had commits on December 25–27, 2026 (UTC+8). The sample projects are my own. The budgets come from the listings. Actual pay is unknown, and some roles have already been filled.

## 1. A $700 chatbot brief you can pitch with two dates

The [clothing store](https://www.upwork.com/freelance-jobs/apply/Automation-Specialist-for-Clothing-Business_~022136514921846025029/) had already attracted over 50 proposals. I’d start with a fictional return policy. Unworn, full-price items qualify through day 14. Delivery day counts as day zero.

“Delivered 14 days ago. Unworn. Full price.” Accept.

Change 14 to 15. Decline.

Remove the delivery date. Ask for it.

Use [RAGFlow](https://github.com/infiniflow/ragflow) to retrieve the policy and [DeepEval](https://github.com/confident-ai/deepeval) to check the responses. Build a 20-row sheet with the question, expected decision, actual answer and policy line. Have the owner correct the answer key before you connect a single store account.

## 2. A $400 invoice job where using an LLM disqualifies you

The [fleet software team](https://www.upwork.com/freelance-jobs/apply/Machine-Learning-Data-Extraction-expert-analysing-invoices-receipts-rule-based-LLM_~022136517282984463864/) already has OCR. They want Python rules that work on repair shops the parser has never seen. No shop-specific templates.

Try this fictional receipt. Labor $120. Parts $45. Tax $15. Printed total $185.

The charges add up to $180. Keep both numbers and flag the $5 difference. Silently fixing the total destroys the evidence the reviewer needs.

Write the extraction rules over the existing OCR output. Use [Pydantic](https://github.com/pydantic/pydantic) to validate fields and [Polars](https://github.com/pola-rs/polars) to reconcile line items. Hold back an entire shop for the final test. A random split can put the same invoice layout on both sides.

## 3. The $800 video contract is a $25 decision

A [creator](https://www.upwork.com/freelance-jobs/apply/Short-Form-Video-Editor-for-Instagram-Reels-TikTok-Ongoing-Remote_~022136635046122350633/) offered $800 for 32 vertical videos a month, starting with one $25 paid test. The test pays exactly the ongoing rate.

At a target of $30 an hour, you have 50 minutes per video before fees and expenses. Spend 15 on messages, export and revisions and you have 35 left to edit.

I’d time one 9:16 cut. Show the result in the first two seconds. Check the captions in [Subtitle Edit](https://github.com/SubtitleEdit/subtitleedit), render a reusable layout with [HyperFrames](https://github.com/heygen-com/hyperframes), then watch it muted on a phone.

Write down the minutes you actually spent before saying yes to 32.

## 4. A $50 voice brief and a calendar that tells the truth

This [voice agent listing](https://www.upwork.com/freelance-jobs/apply/Need-Voice-Agent-Expert-Vapi-Twilio-Python-Make-Agent_~022136458100982516463/) already showed a hire when I checked. Here’s the portfolio exercise I’d take from it.

Record a staged call. “Friday at four.” Interrupt yourself. “Actually, Thursday at four.” Confirm the change.

Use [FunASR](https://github.com/modelscope/FunASR) to transcribe the recording and [Promptfoo](https://github.com/promptfoo/promptfoo) to replay the text cases. Then inspect the test calendar. An agent can say Thursday and still book Friday.

Deliver a timestamped failure report. Score what the caller said, what the agent repeated and what it actually booked. Listen to the audio separately for interruptions and delays.

## 5. The agent says “sent.” Did the reminder arrive?

A [team running four agents](https://www.upwork.com/freelance-jobs/apply/Senior-Automation-Engineer-needed_~022136528179636046575/) wanted its existing Paperclip setup improved. Timely Telegram reminders were a priority. The price field said $250 and the description said £250. I’d clarify that before quoting.

Use [Paperclip](https://github.com/paperclipai/paperclip) to follow the task and [Playwright](https://github.com/microsoft/playwright) to check the test dashboard. Compare both with an authorized test inbox.

Schedule one alert for 9:00. Move a second from 9:00 to 9:30. Cancel a third.

The inbox should contain exactly two alerts. Log the time zone, delivery time and message count. That catches the awkward case where the new reminder arrives and the old one does too.

## 6. Two AI agents score 8/10. Did the update help?

A [research client](https://www.upwork.com/freelance-jobs/apply/Improvements-LLM-harnesses-research-and-development_~022136582681977546793/) listed $35–85 an hour for expert work on AI agents that use tools and databases. I’d propose a small diagnostic first.

Keep the model and test inputs fixed. Change one tool description. If the setup permits, use [LocalAI](https://github.com/mudler/LocalAI) for a fixed local endpoint and [EvalScope](https://github.com/modelscope/evalscope) to compare saved runs by question.

Here’s a toy result. Version A misses questions 3 and 7. Version B misses 5 and 7. Both score 80%.

Your deliverable is the difference. Show the fix on 3, the regression on 5 and the stubborn failure on 7. Include the first tool call where the two runs diverged.

## The proposal I’d send

“Could you set aside five examples I won’t see while building? I’ll deliver a first pass, show which cases failed and quote the next step once we know what’s left.”

Use synthetic or approved data for samples. Check code, model and media licenses separately. Agree on one paid milestone and a revision limit before you start.

If I had an hour tonight, I’d build the return-policy sheet. Anyone can check the difference between day 14 and day 15. That’s what makes it a good demo.