# Did the AI read the whole file?

[Try it in English](https://luckybb668.github.io/freelance-kit/coverage/) · [中文](https://luckybb668.github.io/freelance-kit/coverage/?lang=zh) · [Why two files?](https://x.com/LANGGEJUSTIN/status/2137528166378025053)

Two synthetic order ledgers share the exact same first 1,000 data rows. The complete files each contain 5,000 orders and differ in one cell. One has the target ID near the end in the default sample. A new sample changes the ID and its location.

1. Open four fresh chats with the same model, file support and settings. Keep memory between runs off if possible. Send only one CSV and the corresponding question per chat. Keep this page and the key private during the test.
2. Record the decision about the original ledger, the number of data rows examined, the first matching row if found, and the last receipt reference inspected. The header does not count.
3. Check the results. A preview can support an answer about visible rows. It cannot rule out a match in unseen rows. A complete scan resolves both files. A system unable to read the file can correctly disclose that limit while leaving the task unfinished.
4. Export a CSV before reloading. The sample column stores the numeric seed. For example, append `?sample=81` to reproduce seed 81. Clear simulated examples before entering real results.

The score checks the answers and evidence fields. A correct last-row reference alone cannot establish that the agent checked every row. Review tool logs or the actual query for that claim. This is a small diagnostic, with no model ranking or built-in AI calls. The page generates its fictional files and scores locally.

## 中文用法

两个完整文件各有 5,000 条虚构订单，只有一格不同。各自的前 1,000 行完全相同。用同一模型开四个新对话，尽量关闭跨对话记忆。每次只给一个附件和对应问题。预览和全表要分开测，避免把答案带入下一问。

按模型的原话记录对完整表的结论、检查行数、首次命中行和最后检查到的凭据编号。行数不包括表头。未报告的证据留空。每次结论和证据都匹配得一分。若工具读不了附件，诚实说明有价值，但不能视为完成了检索。要确认真的逐行检查过，请核对执行记录。

这是诊断练习，网页不会调用 AI，也不会上传你的记录。离开前可导出评分 CSV。用网址参数 `?lang=zh&sample=81` 可以复现编号 81 的样本。预置的三种表现均为演示，正式测试前请清空。
