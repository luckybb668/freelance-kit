# Which tool call changed?

[Compare runs in the browser](https://luckybb668.github.io/freelance-kit/harness/) · [中文页面](https://luckybb668.github.io/freelance-kit/harness/?lang=zh) · [Sample CSV](../sample-06-harness.csv)

The two example runs each score 8/10. Compare the individual rows. The candidate fixed the policy lookup, regressed on the missing SKU and still chose inventory when the region was missing. Seven cases passed in both versions. All ten rows are fictional.

## Try it

Open the page and choose **Compare your runs**. Find **Missing SKU** in B and change the tool from inventory to clarify. Keep the rest of that row. Compare again. B should now score 9/10 with zero regressions. Reorder the rows in B and try again. The comparison uses the case name.

For two independent runs, use this header in both blocks. A tab-separated copy from a spreadsheet works too.

```csv
case,expected_tool,actual_tool,ms
Missing SKU,clarify,inventory,510
```

For one paired CSV, use the eight columns in the sample. The pass flags must match exact tool equality. Clear the inputs before pasting to avoid mixing example and production rows. Rows are matched after trimming outside spaces. Names are case-sensitive. Keep the expected tool fixed across runs. Keep values on one line, quote commas in a CSV field and double internal quotes. The page rejects duplicate and missing cases, unsafe spreadsheet prefixes, mismatched flags and nonnumeric elapsed times. Use up to 1,000 cases per run, 150 characters per cell, and milliseconds from 0 through 999999999.999 with at most three decimal places.

Compare the first tool choice for each case. Neither arguments nor final answers are checked. A negative time difference means the candidate was faster. Use repeated runs to study reliability and timing. The full CSV download includes all cases even when a filter is applied. The copy button produces English text for a CI report. Nothing is sent to a CI service.

The page works offline as a single HTML file. Input is held in the current tab. Use anonymized test cases. No API key or account is required.

## 中文操作步骤

两份模拟结果各通过 8 个用例，共 10 个。新版修好了查政策，缺少商品编号时却直接查库存。两个版本在缺少地区时都出错。另有 7 项两次都对。

点“对比自己的结果”，在 B 部分找到 Missing SKU，把 inventory 改为 clarify，保留时间。再次对比，新版应为 9 分，新增错误应为零。调整新版行序再试，结果仍然相同。

两份独立数据各含四列，用例名、预期工具、实际工具、耗时。列名见上方示例。已有八列样表时，请选“一张对照表”。预期工具一致才算通过，两个通过标记应按 1 或 0 填写。输入去除首尾空格，区分大小写。缺行、重名、更换预期结果或标记与实际选择矛盾时，会提示修正。支持逗号与制表符，每条用例占一行，每份最多 1,000 行，每格最多 150 个字符。毫秒数非负，最多九位整数和三位小数。

页面只对比每个用例记录的一次工具选择。结果不代表回答质量或多次运行的可靠性。建议固定模型和测试输入后重复测量。无需登录和密钥，可断网使用。数据在当前页面处理，请使用脱敏信息。导出的 CSV 包含全部结果，英文摘要只会复制到本地。
