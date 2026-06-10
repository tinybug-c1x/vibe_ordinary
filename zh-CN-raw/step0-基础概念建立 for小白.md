# step0\-基础概念建立 for小白

# step0\.0\-认识 Vibecoding

## 一、教程内容

- Vibecoding概念介绍：你说人话，ai干活。

- 课程过程\+内容：虽然宗旨是“完全不会代码也能一键做产品”，但是和 AI 协作的过程难免涉及一些代码的复制粘贴，请勿bug恐惧，压力给到ai就行了，想法最终目标是变成可运行的小项目。

- 建立正确认知：AI 虽然是万能助手，但你仍然需要有一个明确的idea和目标结果，把它当成一个任劳任怨干活的外包乙方公司就行。

## 二、先弄懂两个核心概念

### 1\.  Prompt 是什么

- Prompt： 输入给模型读到的文本内容。

    - Agent prompt一般指固定在某一次请求的文本，如agent\_xiaoai\_step1有内置"step1\_ prompt1"，此时大家每次使用xiaoai的时候第一步实际流程是："step1\_ prompt1"\+" 大家这次输入的内容"，每个step都可以写一个准确而巧妙的agent

- 它适合拿来做：任何不复杂的环节（提思路、写初稿、解释报错、生成一小段代码）

### 2\. Agent 是什么

- Agent 不只是“回答你”，而是会围绕目标连续执行多步操作。

- 它可能会读取文件、修改代码、运行命令、根据报错继续修复。

- 重点理解：大部分开发情况不是问一次就结束，而是一个持续迭代过程。——agent可能包含多个prompt设计，但单个prompt不一定能得到功能完整的agent

## 三、Vibecoding 的基本流程

#### 流程：

> **3/4/5: 获得代码↔️改代码** 是一个从头到尾贯穿不可以偷懒的环节哦
> 
> PLUS：但是话再说回来：氪金使用高智商人工智能（claude\-opus\-4\-7； gpt\-5\.5等）可以省很多力，一遍就过的概率奇高
> 
> 

1. 想法提出：先和ai说清楚你要做什么。

2. 流程设计：agent的不同功能分别涉及哪些模型的几次思考与搭配

3. 运行测试：在本地把程序跑起来。

4. 报错反馈：看懂报错，不逃避报错。

5. 修复：让 AI 协助定位和修改问题。

6. 最终测试：确认“不报错”之外，功能也真的对。

7. 发布：把能用的结果部署到局域网/公网上。

#### 涉及内容：

- 文件夹读写

- 提示词：把需求尽量描述明确。

- 代码：让 AI 生成第一版。

## 👉前面内容太长不看

## 👉👉第0\.0课小结

- Vibecoding简述：你说人话，agent替你干活。

课程内容（根据需求选择性学习）：如何获得ai员工，如何说ai员工听得懂的人话，如何合理安排ai岗位，如何有效监督ai干活。

- AI 员工质量良莠不齐，低质量员工就是要多费些精力。

> 大部分国产模型问题都很严重，1分价钱0\.5分货，但是肯多花几块钱就有质变了😜
> 
> 

- 好结果来自：老板目标明确\+员工持续努力

1. AI 不会读心。你给它的信息越清楚，它给你的结果越接近你想要的。

2. 没必要为了vibe而vibe，但是可以为了coding而vibe，有明确的涉及coding的目的与需求时：其实这个实践过程其实是可以帮助大家建立更加系统的方案设计与解决的能力

# step0\.1\-基础知识

不要焦虑，不会是正常的，根据自己的需求进行学习

——没什么非要学会不可的，大家都有自己的事要干

直通车和小纲：

1. 展示与呈现：只写了网页部署的一些概念 （仅做个agent给自己用的同学可直接跳过）

2. 模型的认识，就写了2行

3. vscode：有个下载链接

4. codex：有个简单介绍和github链接

## 展示与呈现

### 网页版本

#### 公网部署是什么

> 网上很多人嘲讽vibecoding初学者的时候可能会说：
> 
> "快看我新做的agent，链接在这里～：http://localhost:8000/"
> 
> "xxx说自己会vibecoding了给我发了个demo，http://127\.0\.0\.1:5000/给我看笑了"
> 
> 

给大家喂一口鸡汤：

1. 除了天天做这个的，大家其实都不知道这个东西什么意思，听不懂很正常

    1. 下去 搜了一下，好复杂一点都看不懂！！！：

    2. 没关系，这个知识只有对需要将项目发送给他人使用的同学需要学

真需要学习了的话，我这里简单写两行，真用到了再问gpt去

#### 👉这里❗️：

**3种常见类型**：仅自己可见，仅同城/同wifi可见，全部可见

**对应开头举例**：仅自己可见：http://localhost: …… http://127\.0……:，同城/同wifi可见：192\.168，全部可见：www\.……\.com/cn，

### 应用程序开发：

小张没做过，小张不熟，待小张研究一下，小张是个很严谨的人，没亲手做过的东西不会搜一下然后直接放上的

## 模型的认识

只需要知道1句话就够啦 

介绍2个常见的代表模型

会说话的不会画画，会画画的不会说话

### gpt

输入：图片音频文本均可（能输入哪些主要看模型文档对于这个型号的说明）

输出：文本，部分gpt可同时生成音频

知名公司gpt举例：

### diffusion

输入：文字 / 文字\+图片

输出：图片 / 视频

知名公司的diffusion举例：

图片：gpt\-image\-2，nano banana pro，seedream 5\.0等

视频：kling3\.0，快乐小马，seedance2\.0

## VScode

作为代码工具代表介绍

很多教程都有用到：

vscode是一个 插件很多的  ，  管理代码很方便   的工具，当成个app用就行，网上很多教程都基于它就顺便介绍两句。

> 小张锐评：免费，强大，护眼
> 
> 

官网地址：https://code\.visualstudio\.com/download

其实几乎所有的开发需求都可以靠打开本地terminal解决，但是vscode看着舒服点，**可根据需求复杂度选是否下载**。

## Codex

作为agent的代表介绍

是一个流程设计的非常非常非常巧妙的agent，

> [官网地址](https://chatgpt.com/zh-Hans-CN/codex/for-developers)打不开没关系，github这个能打开：https://github\.com/openai/codex
> 
> GitHub也打不开请上知乎/csdn上搜索github镜像或加速器
> 
> 想进openai官网的话：开完github镜像后在github上面找个🪜
> 
> 开完🪜后，选择除了**香港**以外其他的地址就可以打开了
> 
> 

它内置了意图判断的流程，需求设计的流程，执行方案的流程，以及反向检查和验证的流程，它还可以通过阅读网页前端的html内容来让你感觉到你们看到了同一个网页

### 同类产品

Claude code，trea， openclaw等（国内似乎trea更合规）

# step0\.2\-应用逻辑与认知

如上文所述：codex等agent集成前端已经是功能强大的现成的劳动力/效率工具了

那么如何理解下文的各个功能的实现形式？⬇️⬇️⬇️

如何获得ai员工，如何说ai员工听得懂的人话，如何合理安排ai岗位，如何有效监督ai干活

## 如何获得ai员工

因为codex本身功能已经足够强大，而且还有技能库可共享，所以需要先明确：

### 什么场景需要额外建设ai员工？

1. 专业且垂直的领域\+需求（涉及大量外界内容输入\+具体分析能力\+定时自动运行能力）

    如：财报每日推送员，运营数据分析员，短剧制作导演/编剧，海报设计师

2. 特征/技能要求鲜明，人设明确

    如：ai日语家教/ai长篇小说攥写

3. 当前所有现有的环节效果都不够稳定，希望额外建立一个supervisor

4. codex使用时用的不是原版而是国产接口虽无需🪜，但可能会导致丰富多彩的技能库打不开，可自行建设

5. 其他，如：单纯的想弄一个废话少点用着方便的agent

### 如何获得ai员工

1. 现成员工数名\-\-agent软件里内置默认的agent：功能已经十分强大了

> 现在市面上几乎所有的vibecoding教程都是用的"现成员工"默认agent去搭建企业功能平台，设计简单小游戏或文本编写等
> 
> 

2. 开放的人才市场\-\-agent的公开技能库：[github链接](https://github.com/openai/skills/tree/main/skills/.system)（以codex为例）

> 很多人会分享自己培养好的ai员工，可见非常多📕的帖子，这里就不举例了
> 
> 

3. ai猎头\+ai管培\-\-skill creator功能：给现成的员工你目标的岗位JD，让ai为你初步培养这个技能点的ai员工

> 用"现成员工"默认agent去通过代码设计调用请求"员工培养"输出到飞书或网页
> 
> 



![Image](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=MmU4YTE4MWE3NmFkYjM2ZTYxZDFjNjdlNzBiZDE5NDBfZWE5YzUxNjZmMTA5MjFhOGYyYTQ4MmY3OWNkODdhMjFfSUQ6NzY0OTc3MzE0MjU0MTU1MjYxM18xNzgxMTE0OTAxOjE3ODEyMDEzMDFfVjM)

### ai员工职能分配

1. 员工可以在飞书对话框内与你进行交互，可以在网页的按钮后面接收到你的需求进行默默工作，还可以住在你的项目文件夹里为你改代码

    1. 根据不同的员工交互需求在不同的交互平台设计不同的交互形式（网页/app/小程序都只是不同的交互平台）

2. 员工之间可以相互监督，2个agent可以共同住在一个文件夹里反复相互批阅对方给出的文档

    1. 常见应用是在一些具体场景的idea提供和方案设计时进行模拟对抗，以达到不断优化的目的

## 如何说ai员工听得懂的人话

这个在早些年叫： prompt工程

但目前整个教程里都不涉及prompt工程的学习，原因：

1. 应用层的具体实现能把需求讲明白就行，需求千变万化各有不同，建议直接使用我的方法：

![Image](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=MTBkYTE0YmFhNjc3OGUwZjAyOGJlZmJmN2VjMWU2MWVfMzUxZWJlMTZjZDNlZTY0NTgxZjQ0NDRiNzlmZDFhYjdfSUQ6NzY0OTc3OTQyMDI1NzExMTAwOV8xNzgxMTE0OTAxOjE3ODEyMDEzMDFfVjM)

![Image](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=YWNhNGNhZjZlY2YzYjJlNTk4NTA3Mjg3MTEyZWYxOTBfNTY0NDM1NDgxMDBkYmY0YTBkMTMxMjQyZDhiM2VhM2VfSUQ6NzY0OTc3OTg4NDE1OTU1MjcxN18xNzgxMTE0OTAxOjE3ODEyMDEzMDFfVjM)

## 如何合理安排ai岗位

大致解决方案同上，拿不准就问问，大部分情况都没什么问题

可特别强调的部分：

员工劳务派遣难度值排序，由易到难：

1. codex对话框里增加ai员工

2. 自制的网页上增加ai员工

3. 在vscode终端里增加ai员工

4. 在飞书cli上增加ai员工

5. 建一个飞书机器人

vibecoding默认员工的逻辑性，由高到低：（纯主观，仅供娱乐不供参考）

1. claude4\.7（洋）

2. gpt5\.5（洋）

3. deepseek（理科生）

4. kimi（文科生）

5. 其他

## 如何有效监督ai干活

ai监督ai干活，等我写完

