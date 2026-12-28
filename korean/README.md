# Which release got approved?

[Open the Korean comparison](https://luckybb668.github.io/freelance-kit/korean/) · [中文版](https://luckybb668.github.io/freelance-kit/korean/?lang=zh) · [Use the prompts as plain text](prompts.txt)

A meeting proposes two releases. Change just the closing sentence and the answer changes. Then swap the proposals and try again. Use this small check to spot name changes, language switches and invented approvals in summaries.

1. Pick one build for A and one for B. Record the model version, original precision, conversion, final format, app, device and generation settings separately. Keep decoding settings the same.
2. Copy case 1. Start a **fresh chat** in each model. Paste the full answer into its box. Repeat with cases 2 and 3. Use the other three to check whether order matters.
3. Open the answer key after collecting outputs. Ask someone comfortable reading Korean to review meaning. Leave uncertain answers unreviewed.
4. Copy the summary. It leaves out the raw text. If sharing outputs for review, use only these fictional notes. The page makes no inference calls. Answers stay in memory and clear on reload. The sample tab uses invented answers.

| Case | Approved proposal | Expected result |
| --- | --- | --- |
| 1 | First | Podo-7 on April 8 |
| 2 | Second | Sori+2 on April 18 |
| 3 | Neither | 승인 없음 |
| 4 | First | Sori+2 on April 18 |
| 5 | Second | Podo-7 on April 8 |
| 6 | Neither | 승인 없음 |

The local pattern checks look for one exact Latin product token, one expected Korean month and day, and a Hangul syllable outside the date with no other Latin letters. No approval requires the exact fallback after trimming and Unicode normalization. **A match can still say the opposite.** Compare “Podo-7의 4월 8일 배포가 승인됐다.” with “Podo-7의 4월 8일 배포는 승인되지 않았다.” Only the first says the release was approved.

The checks may flag valid variants or miss other languages. Six synthetic cases cannot establish Korean fluency, model quality or the effect of quantization. A difference between two builds only describes those builds on this run.

## 中文操作

1. 为两个版本分别指定 A 和 B。记录设备、应用、模型版本、源文件精度、转换方式、最终格式及生成参数。解码参数尽量保持相同。
2. 每题开新对话。同一题给两个版本的输入要完全一致。先测前三题，再测调整顺序后的三题。
3. 复制完整回答到相应栏，展开参考答案。前两题分别只批准第一项、只批准第二项，第三题两项均暂缓。后三题调换产品顺序。请能看懂韩语的人复核意思，不确定的题保留为待复核。
4. 汇总不含回答原文。示例回答均为虚构。页面在浏览器中运行，刷新清空。离线版解压后打开 `korean/index.html`，点击简体中文即可。

自动规则只核对一次完整的英文产品名、一个韩文日期、日期之外的韩文音节与额外英文字母。两项都未获批时，要求去掉首尾空格并规范化字符后只出现“승인 없음”。名字日期完全正确，句意也可能恰好相反。六题只能用来发现具体错误，无法说明模型整体性能，也无法单独归因于量化。
