# 用 12 个 GitHub 项目，我会怎样给 6 份真实委托写提案？附免费工具箱

12 月 25 日，一家服装店愿意出 700 美元做 AI 客服。同一天，一家车队软件公司开价 400 美元，却明确禁止使用大模型和 AI 接口。

两份提案，我都会用一道客户十秒钟就能判分的测试开场。

客服能分清签收第 14 天和第 15 天吗？发票解析程序能找出 5 美元的差额，同时保留原始账单吗？

[打开免费工具箱](https://luckybb668.github.io/freelance-kit/)，里面有 6 份可以改写的英文提案、57 行练习数据，还有一个能算出每单最多能投入多少时间的计算器。也可以从 [GitHub](https://github.com/luckybb668/freelance-kit) 下载全套资料。

我从 Upwork 挑了六份近期委托，配上 12 个在北京时间 2026 年 12 月 25 至 27 日有代码提交的 GitHub 项目。样品是我设计的，预算来自原始委托。实际成交金额未知，部分岗位已有人接手。

## 1. 预算 700 美元的客服项目，用两个日期切入

这家[服装店](https://www.upwork.com/freelance-jobs/apply/Automation-Specialist-for-Clothing-Business_~022136514921846025029/)收到的提案已经超过 50 份。我会先写一条虚构退货规则。签收当天算第 0 天，未穿的正价商品到第 14 天仍然可以退。

“签收 14 天，没穿过，原价买的。”允许退货。

把 14 改成 15，拒绝退货。

删掉签收日期，让客服追问。

用 [RAGFlow](https://github.com/infiniflow/ragflow) 检索政策原文，用 [DeepEval](https://github.com/confident-ai/deepeval) 检查回复。做一张 20 行的表，逐行列出问题、预期判断、实际回答和政策依据。接入任何店铺账号之前，先让店主校对标准答案。

## 2. 预算 400 美元的发票项目，用大模型就不符合要求

[车队软件团队](https://www.upwork.com/freelance-jobs/apply/Machine-Learning-Data-Extraction-expert-analysing-invoices-receipts-rule-based-LLM_~022136517282984463864/)已经有了文字识别服务。他们想要能处理陌生维修店票据的 Python 规则，不能给每家店单独做模板。

试试这张虚构票据。人工 120 美元，零件 45 美元，税 15 美元，票面合计 185 美元。

逐项加起来只有 180 美元。两个数字都保留，把 5 美元的差额标出来。悄悄改掉合计，复核人员反而看不到问题出在哪。

在已有的文字识别结果上写提取规则。用 [Pydantic](https://github.com/pydantic/pydantic) 检查字段，用 [Polars](https://github.com/pola-rs/polars) 核对明细。把一家维修店的全部票据留到最后盲测。随机拆分容易让同一种版式同时出现在开发集和测试集。

## 3. 每月 800 美元的视频合同，先算清一条 25 美元的账

一位[视频创作者](https://www.upwork.com/freelance-jobs/apply/Short-Form-Video-Editor-for-Instagram-Reels-TikTok-Ongoing-Remote_~022136635046122350633/)愿意每月花 800 美元制作 32 条竖屏视频，先付 25 美元试剪一条。试剪和长期合作的单价完全相同。

假设目标时薪是 30 美元，先不扣手续费和开支，每条最多只有 50 分钟。沟通、导出和返修用掉 15 分钟，真正留给剪辑的只剩 35 分钟。

我会完整计时做一条 9:16 的样片。前两秒先展示成果。用 [Subtitle Edit](https://github.com/SubtitleEdit/subtitleedit) 校对字幕，用 [HyperFrames](https://github.com/heygen-com/hyperframes) 渲染可复用的版式，最后关掉声音用手机看一遍。

记下实际总用时，再决定要不要接下每月 32 条。

## 4. 预算 50 美元的语音项目，日历比客服更诚实

我查看这份[语音助手委托](https://www.upwork.com/freelance-jobs/apply/Need-Voice-Agent-Expert-Vapi-Twilio-Python-Make-Agent_~022136458100982516463/)时，页面已有雇用记录。仍然可以拿它练手，做成作品集里的一个案例。

录一段模拟电话。先说“周五四点”，紧接着打断，改成“其实是周四四点”。确认修改。

用 [FunASR](https://github.com/modelscope/FunASR) 把录音转成文字，再用 [Promptfoo](https://github.com/promptfoo/promptfoo) 重放文字测试。接下来要打开测试日历。客服嘴上说周四，日历里却可能订成周五。

交一份带时间标记的错误报告。分别核对来电者说了什么、客服复述了什么、系统实际订了什么。打断和延迟需要回听原始音频。

## 5. 智能体说“已发送”，提醒真的到了吗？

一个[已有四个智能体的团队](https://www.upwork.com/freelance-jobs/apply/Senior-Automation-Engineer-needed_~022136528179636046575/)想改进现有的 Paperclip 系统，重点是 Telegram 提醒能否按时到达。价格栏写着 250 美元，正文写的是 250 英镑。报价前我会先确认币种。

用 [Paperclip](https://github.com/paperclipai/paperclip) 跟踪任务，用 [Playwright](https://github.com/microsoft/playwright) 检查测试后台，再把两边记录与获准使用的测试收件箱比对。

第一条设在 9 点。第二条从 9 点改到 9 点半。第三条取消。

收件箱里应该刚好有两条提醒。记下时区、收件时间和消息数量，就能发现一种尴尬的问题——改期后的提醒到了，原来的竟然也到了。

## 6. 两版智能体都是 8 分，这次更新有用吗？

一位[研发客户](https://www.upwork.com/freelance-jobs/apply/Improvements-LLM-harnesses-research-and-development_~022136582681977546793/)挂出的时薪范围为 35 至 85 美元，希望专家改进会调用工具和数据库的智能体。我会先提议做一次小范围诊断。

固定模型和测试输入，只改一个工具的说明。条件允许时，用 [LocalAI](https://github.com/mudler/LocalAI) 提供固定的本地模型端点，再用 [EvalScope](https://github.com/modelscope/evalscope) 逐题比较保存的两轮结果。

假设 A 版错了第 3 和第 7 题，B 版错了第 5 和第 7 题。两版都是 80 分。

最值得交付的是差异。第 3 题改善了，第 5 题退步了，第 7 题依然没解决。附上两次运行中首次出现差异的工具调用。

## 我会这样写提案

“能否留出五个开发期间不让我看到的例子？我会先交一版，展示哪些情况还会失败，明确剩余工作后再给下一步报价。”

演示用模拟数据或客户已授权的资料。代码、模型和媒体素材的许可分别核对。开工前先谈妥第一阶段的付费交付和修改次数。

如果今晚只有一小时，我会先做那张退货规则表。第 14 天和第 15 天有什么区别，谁都能判断。这就是它适合拿来演示的原因。