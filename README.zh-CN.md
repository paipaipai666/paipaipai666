<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/skyline-night.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/skyline-sunset.svg">
    <img width="100%" src="./assets/skyline-sunset.svg" alt="wang · 一只白鸟飞过海河与天津之眼，身后散落着彩色像素。">
  </picture>
</p>

你好，我是 **wang**。我做开发工具，让人和 AI 用起终端都顺手。&nbsp;·&nbsp; [English](./README.md)

### 离开一会儿，回到电脑前

<a href="https://github.com/paipaipai666/patty"><img src="./assets/terminal.svg" width="24" align="center" alt="Patty"></a> &nbsp; **哪个终端在等我？** 点一下 [Patty](https://github.com/paipaipai666/patty) 的通知，就能回到等我输入的 Windows 终端。

<a href="https://github.com/paipaipai666/agent-nexus"><img src="./assets/agent.svg" width="24" align="center" alt="AgentNexus"></a> &nbsp; **智能体做了什么？** [AgentNexus](https://github.com/paipaipai666/agent-nexus) 在本机记录每次工具调用，方便我回看。

<a href="https://github.com/paipaipai666/issue-autosync"><img src="./assets/review.svg" width="24" align="center" alt="issue-autosync"></a> &nbsp; **哪些改动待审？** [issue-autosync](https://github.com/paipaipai666/issue-autosync) 接手打了标签的 issue，检查通过后提交草稿 PR。

<details>
<summary><strong>为什么 GitHub 标签当不了锁？</strong> &nbsp;·&nbsp; TLA+</summary>
<br>

在 [issue-autosync](https://github.com/paipaipai666/issue-autosync) 里，我用 TLA+ 模拟了两个 worker 抢同一个 issue 的情形。关掉租约后，模型检查器 TLC 找到了一个只需五个状态就能重现的反例。

```text
1   issue 等待认领
2   A 读到 pending
3   B 也读到 pending
4   A 认领成功
5   B 也认领成功
```

两边都在对方改标签之前读到了 `pending`。启用租约后，两个 worker 会抢着为这个 issue 创建同一个 Git 引用，只有一个能成功。

拿到租约的 worker 会把任务分支和租约引用放在一次原子推送里。如果租约已经被另一个 worker 接管，Git 就会拒绝整次推送。

[看 TLA+ 反例](https://github.com/paipaipai666/issue-autosync/blob/b61215720185de5ec32287ffc665a8da5eefb4cb/model/README.md#the-model-has-teeth) &nbsp;·&nbsp; [看 Go 实现](https://github.com/paipaipai666/issue-autosync/blob/b61215720185de5ec32287ffc665a8da5eefb4cb/internal/workspace/lease.go#L159-L176)

</details>

<details>
<summary><strong>另外四件工具</strong> &nbsp;·&nbsp; MCP 与 DeepSeek Harness</summary>
<br>

- [ssh-pty-mcp](https://github.com/paipaipai666/ssh-pty-mcp) 让智能体多次调用工具时共用一个远程终端。上次 `cd` 去了哪儿，下次就从哪儿接着干。
- [nexus-browser-mcp](https://github.com/paipaipai666/nexus-browser-mcp) 监听页面变化，等页面稳定下来再抓取无障碍树快照。
- [dsh-pstack](https://github.com/paipaipai666/dsh-pstack) 是我维护的 [l246804/dsh-pstack](https://github.com/l246804/dsh-pstack) 分支，给 DeepSeek Harness 加了内置脚本运行器和远程任务派发。
- [dsh-emoji-reaction](https://github.com/paipaipai666/dsh-emoji-reaction) 让模型在消息上贴个表情。有时候，回一个 😑 就够了。

</details>
