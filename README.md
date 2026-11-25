<div align="center">

<img src="./assets/banner.jpg" alt="FieldLu" width="100%" />

<br/>

**把重复的事交给代码。**

学习平台自动化 · 课程资料工程 · AI 工作流

<br/>

<img src="./assets/chip-js.svg" height="30" alt="JavaScript" /> <img src="./assets/chip-tm.svg" height="30" alt="Tampermonkey" /> <img src="./assets/chip-node.svg" height="30" alt="Node.js" /> <img src="./assets/chip-py.svg" height="30" alt="Python" /> <img src="./assets/chip-skill.svg" height="30" alt="Agent Skill" /> <img src="./assets/chip-win.svg" height="30" alt="Windows" />

</div>

---

> 我是 **FieldLu**。有人看到「手动点一百次」的流程会忍着点完，我会先想：这东西能不能写个脚本干掉？
>
> 看到一个平台只提供「一步一步点」的入口，我就想给它补一个批量；看到一本厚厚的教材，我就想把它压成能背的笔记、能导入题库的题目。
>
> 这个仓库里的东西，没有一个是练手 demo —— **先有痛点，再有代码**。

## 🧭 我在做什么

<table>
<tr>
<td width="33%" valign="top">

**🤖 学习平台自动化**

课件批量下载、作业导出 Word、视频文档自动播放、学情汇总、断线自动重连。把人从「必须点、必须等、必须刷」里捞出来。

</td>
<td width="33%" valign="top">

**📚 课程资料工程**

教材与课件 → 可背诵的复习笔记 / 可导入的题库。Markdown 出稿、Word/PDF 合订、按图号抓图、题目校验与装配。

</td>
<td width="33%" valign="top">

**🧩 AI 工作流**

把「做一份 PPT」「出一套复习资料」这类重复流程，封装成可复用的 Agent Skill，让 AI 按标准干活而不是随机发挥。

</td>
</tr>
</table>

## 🚀 精选项目

### 主力

| 项目 | 它解决什么 | 装它 |
| :--- | :--- | :--- |
| **[超星学习通课程资源助手](https://scriptcat.org/zh-CN/script-show-page/9152)** | 自动发现课程里的 PPT / PDF / Word、教学视频与章节测验 / 作业 / 考试 / 随堂练习，按目录树分组，单个与批量下载、题目导出 Word | **[ScriptCat 安装 →](https://scriptcat.org/zh-CN/script-show-page/9152)** |
| **[小雅辅助工具](https://scriptcat.org/zh-CN/script-show-page/5881)** | 功能最全的小雅脚本：课件批量下载 · 作业导出 Word · AI 作答 · 视频文档自动播放 · 学情总览，装完即用 | **[ScriptCat 安装 →](https://scriptcat.org/zh-CN/script-show-page/5881)** |
| **[小雅课程学习助手](https://gitee.com/fieldlu/xiaoya-idle)** | 后台按平台节奏上报学习记录，网页控制台点一点就能操作，多账号支持 | 自动化 |
| **课程资料工程 Skill**（私有） | 教材课件 → 复习笔记与题库的全流程：Markdown 出稿、Word/PDF 合订本、题库校验与装配、按图号抓图 | Agent Skill |

### 顺手写的小玩意

| 项目 | 它解决什么 | 形态 |
| :--- | :--- | :--- |
| **[手写归档](https://gitee.com/fieldlu/xy-handwriting-archive)** | 文字一键转手写笔迹，输出 .hinote / PDF / JPG，纯前端零依赖 | 用户脚本 |
| **[作业提醒助手](https://gitee.com/fieldlu/xiaoya-reminder-assistant)** | Windows 桌面小软件，待完成作业直接贴在桌面上，截止前提醒 | Windows |
| **[校园网自动登录](https://gitee.com/fieldlu/whut-campus-login)** | 双网自动登录与断线保活，开机即连 | 脚本 |
| **[PPT 制作技能](https://gitee.com/fieldlu/whutpptskills)** | 把「做一份像样的 PPT」拆成可复用的技能：标准 / 引擎操作 / 视觉验收 | OpenCode Skill |

<details>
<summary><b>展开：全部仓库（11 个，8 个公开）</b></summary>

```text
fieldlu/
├── chaoxing-course-helper      超星学习通课程资源助手
├── xy-script-assets            小雅平台 Tampermonkey 脚本集
├── xiaoya-idle                 小雅课程学习助手
├── xy-handwriting-archive      文字转手写笔迹
├── xiaoya-reminder-assistant   小雅作业提醒（Windows 桌面）
├── whutpptskills               PPT 制作技能
├── whut-campus-login           校园网自动登录与保活
├── whut-psy-test               心理测评自动填写
├── course-review-materials     课程资料工程 Skill（私有）
├── wut_assistant               党校学习助手（私有镜像）
└── xiaoya-bank                 自用题库云仓库（私有）
```

</details>

## 🧰 工具链

| 领域 | 常用 |
| :--- | :--- |
| 脚本与用户脚本 | `JavaScript` · `TypeScript` · `Tampermonkey` |
| 运行时 | `Node.js` · `Python` |
| 资料工程 | `Markdown` · `Word / PDF 生成` · 题库装配 |
| AI 工作流 | `Agent Skill` · 提示词编排 · 自动化流水线 |
| 环境 | `Windows` · `Git` · `Gitee` |

## 📈 一点数据

<div align="center">

| 仓库 | 公开 | 近一年提交 | 最长连续 | 连续贡献 |
| :---: | :---: | :---: | :---: | :---: |
| **11** | **8** | **764** | **11 天** | **3 天** |

</div>

## 🌱 最近在忙

- 打磨**超星课程资源助手**的下载稳定性：超时拆成首段 / 空闲 / 总时长三层，框架挂了自动重开再试
- 推进**课程资料工程 Skill 1.1**：从「能出资料」到「出的资料能直接背、能直接导题库」
- 维护脚本资源仓库：通知配置、版本号、更新通道这些小但必需的东西

## ☕ 如果这些工具帮你省下了时间

> 代码是免费的，时间不是。如果你用着顺手，可以来 **[爱发电](https://ifdian.net/a/blankarios)** 请我喝一杯，或者只是留个言说声「好用」。

<div align="center">

**[Gitee](https://gitee.com/fieldlu)** · **[爱发电](https://ifdian.net/a/blankarios)**

<sub>© 2026 FieldLu · 这个主页由 README 驱动 · 用 Markdown 和一点强迫症写成</sub>

</div>