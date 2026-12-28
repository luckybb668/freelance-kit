# A blue shoe is listed as red. Which record is wrong?

[Open the checker](https://luckybb668.github.io/freelance-kit/catalog/) · [Excel template](Catalog-color-audit.xlsx) · [Sample TSV](sample.tsv) · [中文操作步骤](#中文操作步骤)

1. Open the preloaded example. The 30 synthetic SKUs include **24 matches, 4 conflicting labels and 2 unknowns**.
2. Select `S02-RED`. Its catalog says red, while the photo label says blue. A mismatch tells you where to look. It cannot tell you which record to change.
3. Compare both labels with an independent warehouse check. If the physical item is red, check the assigned photo. If it is blue, check the listing and SKU mapping. If neither is confirmed, hold the change.
4. Export the review CSV. Keep the six uncertain rows separate until someone confirms the evidence.

In the [Excel template](Catalog-color-audit.xlsx), paste values into columns A–C on rows 11–40. Clear previous box colors in E. Try red and then blue in E15 for the sample SKU. The next step in G changes. Filter column G to see what needs follow-up.

For your own data, paste tab-separated rows with the headers `sku`, `catalog_color` and `photo_label`. Use red, blue or black for catalog colors. Use `unknown` for unclear photo labels. Labels can come from a reviewer or a vision model. The checker compares text fields and runs locally in the browser. It does not process images or edit a store. The pricing example is illustrative.

## 中文操作步骤

[打开商品检查器](https://luckybb668.github.io/freelance-kit/catalog/?lang=zh) 可直接用中文。也可以解压整个仓库，离线打开 `catalog/index.html`。

1. 先用页面自带的 30 行虚构样表。预期是 **24 行一致、4 行冲突、2 行待确认**。
2. 选中 `S02-RED`，商品页写红色，照片标签却是蓝色。这两条信息只能说明有冲突。
3. 用仓库独立核验实物。实物是红色就查配图，是蓝色就查商品页及 SKU 对应关系。证据不足时先暂停修改。
4. 导出复核表，交给负责人逐一核对这 6 行。

在 [Excel 模板](Catalog-color-audit.xlsx) 中，把数据按值粘贴到 A11 至 C40，并清空 E 列的旧记录。用原始样本试一下，在 E15 选 red 再选 blue，检查 G15 的建议如何改变。

使用自己的数据时，按 [样表](sample.tsv) 的三列格式，从表格复制并粘贴。商品颜色可填 red、blue、black，照片看不清时填 unknown。照片标签可由人工或外部视觉模型提供。页面在浏览器本地比较文字标签，不读取图片，也不会改动店铺。页面报价仅供演示。
