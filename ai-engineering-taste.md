# AI 时代的工程品味

执行越来越便宜，稀缺的是判断力、品味，以及把复杂问题想透的耐心。这里只留五篇文章和三个演讲，新同事入职可以找半天静下心看完。

## 文章

1. [Why is quality so rare?](https://karrisaarinen.com/posts/why-is-quality-so-rare/)（Karri Saarinen / Linear，2025.05，约 6 分钟，附 [Config 2025 演讲](https://www.youtube.com/watch?v=pCil7YNhNCU)）
   工具让做东西越来越快，愿意花心思打磨细节的产品反而越来越少。Linear 的做法很直白：半成品只留在内部试用，bug 一周内清掉，小团队靠人的判断和品味守住质量。

2. [How to Do Great Work](https://paulgraham.com/greatwork.html)（Paul Graham，2023.07，约 35 分钟）
   讲怎么挑值得花时间的问题。顺着好奇心走到领域最前面，自己发现别人还没注意到的空缺，保持独立判断，错了就干脆承认。对习惯在学校里等别人出题的人尤其有用。

3. [Malleable software: Restoring user agency in a world of locked-down apps](https://www.inkandswitch.com/essay/malleable-software/)（Ink & Switch，2025.06，约 35 分钟）
   现代软件越来越像封闭的家电，数据锁在各自应用里，用户只能迁就软件。这篇长文提出另一条软件观：好软件应该像工匠的工作台，数据开放、工具可组合，从普通使用到按需改造有一条平缓的坡道。AI 能拉低修改门槛，但底层架构本身也要可检视、可组合，改起来才顺手。

4. [How AI assistance impacts the formation of coding skills](https://www.anthropic.com/research/AI-assistance-coding-skills)（Anthropic，2026.01，约 8 分钟）
   Anthropic 做的一个 52 人对照实验，让工程师学一个没用过的异步库 Trio。直接让 AI 写代码或反复让 AI 改 bug 的人，事后测验比自己手写低了 17 分（50% 对 67%），时间也没省下来。先问 AI 原理、再自己动手写和排错的人掌握得最好，速度也很快。熟悉的活可以交给 AI 提速，学新东西时还是自己动手成长更快。

5. [Understanding is the new bottleneck](https://www.geoffreylitt.com/2026/07/02/understanding-is-the-new-bottleneck)（Geoffrey Litt，2026.07，约 7 分钟）
   AI 几分钟就能写出几千行代码，人跟不上就会失去对系统的控制。弄懂代码不只是为了过审，更是为了保住自己参与修改和设计的能力。文里给了几个直接能用的做法：让 Agent 按逻辑画图拆解并出几道小题考自己，或者临时搭个能点着看的小工具帮团队一起看懂。

## 视频

1. [The Software Atelier](https://ai.engineer/code/2026/talks/armin-ronacher)（Armin Ronacher，AI Engineer CODE 2026，20 分钟，页面有文字稿）
   Flask 作者拿自己重度用 AI 一年的真实数据说话：单个任务的 P90 时长从 2.5 分钟涨到 14 分钟以上，一年开了 141 个项目，还在认真维护的只有十几个。先守住质量和标准，把小东西磨好，再谈批量生产。

2. [Software Is Changing (Again)](https://www.youtube.com/watch?v=LCEmiRjPEtQ)（Andrej Karpathy，YC 2025，约 40 分钟）
   讲软件怎么从手写代码走到自然语言编程。他拆解了大模型的脾气（有些地方很聪明、有些地方很笨、跨会话记不住事），提出产品需要把自主程度做可调，并把界面做成让人一眼能检查对错的样子。

3. [The New Code](https://www.youtube.com/watch?v=8rABwKRsec4)（Sean Grove，21 分钟）
   代码越来越像需求的编译产物。把问题边界、取舍和规格想透写清，比守着一堆随时能重新生成的代码重要得多。
