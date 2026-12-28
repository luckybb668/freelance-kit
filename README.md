# 12 GitHub Repos for 6 Real Freelance Briefs

**[Open the free toolkit →](https://luckybb668.github.io/freelance-kit/)** · [Download ZIP](https://github.com/luckybb668/freelance-kit/archive/refs/heads/main.zip) · English / 简体中文

**[Try the catalog color checker](https://luckybb668.github.io/freelance-kit/catalog/)** · [Excel template](catalog/Catalog-color-audit.xlsx) · [30 sample SKUs](catalog/sample.tsv) · [Walkthrough](catalog/README.md)  
A blue shoe is listed as red. Use the warehouse record to decide what to fix. [用中文看操作步骤](catalog/README.md#中文操作步骤)

**[Compare two agent runs by case](https://luckybb668.github.io/freelance-kit/harness/)** · [10-row test sheet](sample-06-harness.csv) · [中文逐项对比](https://luckybb668.github.io/freelance-kit/harness/?lang=zh)  
Both examples score 8/10. Find the new failure, fix it in the sample and copy the CI summary.

**[Did the AI read the whole file?](https://luckybb668.github.io/freelance-kit/coverage/)** · [Four-chat test](coverage/README.md) · [中文测试](https://luckybb668.github.io/freelance-kit/coverage/?lang=zh)  
Two 5,000-row files share a preview. One contains the order. See when your AI has enough evidence to answer.

**[Which release got approved?](https://luckybb668.github.io/freelance-kit/korean/)** · [Korean prompt set](korean/prompts.txt) · [Answer key](korean/README.md) · [中文版](https://luckybb668.github.io/freelance-kit/korean/?lang=zh)  
Two models, six short Korean notes and one changed decision. Catch a summary with the right date and the wrong verb.

![$700 for an AI agent. $400 for a job that prohibits LLMs.](cover.png)

**27 Dec 2026 · @LANGGEJUSTIN**

For offline use, extract the ZIP and open `index.html` in your browser. The kit runs offline. English and 简体中文 are included. The source links open online. [Directory CSV](directory.csv) · [English guide](article.md) · [中文全文](article.zh-CN.md)

Six recent Upwork briefs inspired these exercises. The listings are examples of demand. Some positions have already been filled. Figures are posted terms, not verified pay. Each exercise uses fictional data. The repository links identify independent tools, not endorsements by the buyers.

## Pick one sample

| Job | Practice sheet | Suggested tools |
| --- | --- | --- |
| [Returns desk](https://www.upwork.com/freelance-jobs/apply/Automation-Specialist-for-Clothing-Business_~022136514921846025029/) | [20 rows](sample-01-upw.csv) | [RAGFlow](https://github.com/infiniflow/ragflow) + [DeepEval](https://github.com/confident-ai/deepeval) |
| [Receipt reconciliation](https://www.upwork.com/freelance-jobs/apply/Machine-Learning-Data-Extraction-expert-analysing-invoices-receipts-rule-based-LLM_~022136517282984463864/) | [8 rows](sample-02-fleet.csv) | [Pydantic](https://github.com/pydantic/pydantic) + [Polars](https://github.com/pola-rs/polars) |
| [One paid vertical cut](https://www.upwork.com/freelance-jobs/apply/Short-Form-Video-Editor-for-Instagram-Reels-TikTok-Ongoing-Remote_~022136635046122350633/) | [7 rows](sample-03-video.csv) | [Subtitle Edit](https://github.com/SubtitleEdit/subtitleedit) + [HyperFrames](https://github.com/heygen-com/hyperframes) |
| [Voice agent audit](https://www.upwork.com/freelance-jobs/apply/Need-Voice-Agent-Expert-Vapi-Twilio-Python-Make-Agent_~022136458100982516463/) | [6 rows](sample-04-voice.csv) | [FunASR](https://github.com/modelscope/FunASR) + [Promptfoo](https://github.com/promptfoo/promptfoo) |
| [Reminder delivery test](https://www.upwork.com/freelance-jobs/apply/Senior-Automation-Engineer-needed_~022136528179636046575/) | [6 rows](sample-05-remind.csv) | [Paperclip](https://github.com/paperclipai/paperclip) + [Playwright](https://github.com/microsoft/playwright) |
| [Tool-use regression report](https://www.upwork.com/freelance-jobs/apply/Improvements-LLM-harnesses-research-and-development_~022136582681977546793/) | [10 rows](sample-06-harness.csv) | [LocalAI](https://github.com/mudler/LocalAI) + [EvalScope](https://github.com/modelscope/evalscope) |

## 1. Returns desk

A clothing store wants an AI support agent. The listing attracted 50+ proposals. I’d send a test a store owner can grade in a minute.

Use a fictional policy. Unworn full-price items qualify through day 14, counting delivery as day zero. Exclude final sale. Clarify missing details. Hand damage and unlisted questions to a person.

Give the owner a 20-row answer key. Change day 14 to day 15. The decision must flip. Remove the delivery date and the agent should ask for it. Every policy claim needs a source.

One policy, one language, one review. Exclude store integration and live refunds.

> Could we start with a paid check of your returns policy? I’ll bring 20 test questions and flag every answer that invents a rule or needs a person.

## 2. Receipt reconciliation

A fleet software team already has OCR. The buyer rules out LLMs, paid or free AI APIs, and layouts tailored to individual repair shops.

Keep the OCR. Write Python rules over its text and coordinates. Start with a $120 repair, $45 part and $15 tax. The printed total is $185. Would your parser accept it?

Return the original fields, a $5 discrepancy and a review flag. Set aside whole shops for the final test. Report errors by field, including missing lines, even when totals match.

Agree on sample count, accuracy targets and exception handling. The two libraries validate results. You write the extraction rules.

> Could you hold back one shop’s receipts? I’ll build against the other layouts and return a field-by-field scorecard on the unseen shop.

## 3. One paid vertical cut

A creator offers $25 for one paid test and $800 for 32 finished reels per month. The per-video price stays at $25. The test tells you whether the pace works.

Use footage you own for a portfolio sample. Open with the finished result in the first two seconds. Cut a 9:16 clip and verify product names against the source.

Deliver the MP4 and a revision log. Watch once muted on a phone. Can you read every caption? If you aim for $30/hour with zero fees or expenses, the entire job gets 50 minutes.

Count messaging, render, upload and revisions. Confirm rights to footage and whether source files are included.

> I’d start with the paid test reel. Can we agree on one reference cut and one consolidated revision before we commit to the monthly volume?

## 4. Voice agent audit

A voice support brief asks for smoother calls and a review of failure points. The listing shows a hire. Use it as a practice brief.

Record a staged call. Say “Friday at four,” then interrupt with “Actually, Thursday at four.” Track the transcript, final answer and action log separately.

Deliver six cases with timestamps. The final answer should say Thursday. The test calendar should show one Thursday booking and none on Friday. Listen to the audio to grade interruptions.

Use consented or staged audio. Text checks alone cannot measure talk-over or latency. Model licenses are separate.

> Could we replay six staged calls first? I’ll mark where each error starts, from transcription to the answer to the action your system actually takes.

## 5. Reminder delivery test

The buyer has four agents and wants reminders to reach Telegram on time. The listing shows $250 in the price field and £250 in the description. Confirm currency first.

Keep the existing install. In a test workspace, schedule a 9 a.m. reminder, reschedule another and cancel a third. Record the expected time zone and the actual receipt time.

Hand over a delivery log. Compare the task screen with a consenting test recipient’s inbox. A green dashboard alone cannot prove delivery. Flag duplicates and late or missing alerts.

Use Playwright for a test dashboard only. Verify receipts separately. Keep production users out of the test.

> Your brief lists two currencies. Which one should I quote in? I can start by checking one due, one moved and one cancelled reminder against a test inbox.

## 6. Tool-use regression report

A research client wants to improve agents that use multiple tools and databases. The listing showed “2 days ago” on Dec 27. I’d scope a diagnostic before promising a better model.

Use the same approved model, test inputs and data. Change one tool description. Run each version on ten tasks. Keep both traces.

Return a table of wins, regressions and unchanged cases. Include the first differing tool call and elapsed time. Two systems can both score 8/10 and still fail different customers.

Use a compatible local endpoint if the buyer approves it. Keep their production model fixed otherwise. Ten examples diagnose failures without establishing a general win.

> Can we agree on ten failing or fragile examples? I’ll compare the two runs question by question and show what got worse alongside what improved.

## Scope and sources

Every listed project has a linked commit between Dec 25 and 27, Beijing time. Check the pinned license and the license of your installed version. Model weights, content and services can have different terms. No linked code, customer files or model weights are distributed here.

Before bidding, agree on the inputs, pass criteria, review round and what counts as a new request. Use authorized data only. A sample or a test fixture does not demonstrate production readiness.
