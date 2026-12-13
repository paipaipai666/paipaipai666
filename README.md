<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/skyline-night.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/skyline-sunset.svg">
    <img width="100%" src="./assets/skyline-sunset.svg" alt="wang · A white gull trails pixels over the Haihe and the Tianjin Eye.">
  </picture>
</p>

Hi, I’m **wang**. I build tools for people and AI agents who share a terminal. &nbsp;·&nbsp; [简体中文](./README.zh-CN.md)

### When I get back to my desk

<a href="https://github.com/paipaipai666/patty"><img src="./assets/terminal.svg" width="24" align="center" alt="Patty"></a> &nbsp; **Where am I needed?** [Patty](https://github.com/paipaipai666/patty) jumps to the pane waiting for my input on Windows.

<a href="https://github.com/paipaipai666/agent-nexus"><img src="./assets/agent.svg" width="24" align="center" alt="AgentNexus"></a> &nbsp; **What did the agent do?** [AgentNexus](https://github.com/paipaipai666/agent-nexus) logs each tool call on my machine.

<a href="https://github.com/paipaipai666/issue-autosync"><img src="./assets/review.svg" width="24" align="center" alt="issue-autosync"></a> &nbsp; **What’s ready for review?** [issue-autosync](https://github.com/paipaipai666/issue-autosync) turns labeled issues into draft PRs.

<details>
<summary><strong>Why a GitHub label isn’t a lock</strong> &nbsp;·&nbsp; TLA+</summary>
<br>

Can two workers pick up the same issue? I modeled the race in [issue-autosync](https://github.com/paipaipai666/issue-autosync). With the lease disabled, the TLA+ model checker found a counterexample in five states.

```text
1   Issue is pending
2   A reads pending
3   B reads pending
4   A claims the issue
5   B claims it too
```

Both workers read `pending` before either changed the label. With leases enabled, they compete to create a Git ref for the issue. Only one succeeds.

The winner pushes the task branch and the lease ref together. If another worker has taken over, Git rejects the whole push.

[TLA+ counterexample](https://github.com/paipaipai666/issue-autosync/blob/b61215720185de5ec32287ffc665a8da5eefb4cb/model/README.md#the-model-has-teeth) &nbsp;·&nbsp; [Go implementation](https://github.com/paipaipai666/issue-autosync/blob/b61215720185de5ec32287ffc665a8da5eefb4cb/internal/workspace/lease.go#L159-L176)

</details>

<details>
<summary><strong>Four more tools</strong> &nbsp;·&nbsp; MCP &amp; DeepSeek Harness</summary>
<br>

- [ssh-pty-mcp](https://github.com/paipaipai666/ssh-pty-mcp) keeps a remote shell alive between tool calls. The next command remembers where `cd` took you.
- [nexus-browser-mcp](https://github.com/paipaipai666/nexus-browser-mcp) waits for the page to settle before taking an accessibility tree snapshot.
- [dsh-pstack](https://github.com/paipaipai666/dsh-pstack) is my fork of [l246804/dsh-pstack](https://github.com/l246804/dsh-pstack). It adds a bundled script runner and remote dispatch for DeepSeek Harness.
- [dsh-emoji-reaction](https://github.com/paipaipai666/dsh-emoji-reaction) lets the model react to a message with a single emoji. Sometimes 😑 says it all.

</details>
